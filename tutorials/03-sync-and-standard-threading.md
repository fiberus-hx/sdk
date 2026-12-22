# 03 — Synchronization, Atomics & `sys.thread`

**Level:** Intermediate  
**Goal:** Understand fiber teleportation (migration), share state safely with `haxe.atomic.*`, and see how Fiberus makes standard `sys.thread` locks and queues work without ever stalling an OS thread.

---

## 1. Plot Twist: Your Fiber Can Teleport

Once you turn on `Fiber.createWorkers(n)`, two super important things become true:

1. **True parallelism:** Two fibers can run at the *exact same nanosecond* on two different CPU cores.
2. **Carrier migration:** A fiber might fall asleep on carrier `#1` (at `Fiber.yield()`, `Counter.wait()`, `Timer.sleep()`, `Mutex.acquire()`, or any I/O) and wake up a millisecond later on carrier `#3`.

That leads to two simple house rules:
- **Don't mutate shared objects, arrays, or maps from multiple fibers without synchronization.** (Same rule as threads — race conditions don't care how lightweight your coroutines are!)
- **Don't assume `Fiber.getThreadId()` stays the same across a yield or I/O call** (unless you explicitly pin the fiber — we'll show you how in [Tutorial 6](06-native-interop-and-production.md)).

Thankfully, coordinating fibers in Fiberus is clean and fast. Let's look at your three best tools.

---

## 2. Lock-Free Sharing with `haxe.atomic`

For shared counters, stop flags, and publishing fresh snapshots, Haxe's `haxe.atomic` package compiles straight to CPU atomic instructions:

- `haxe.atomic.AtomicInt` — atomic 32-bit `Int` (`load`, `store`, `add`, `sub`, `and`, `or`, `xor`, `exchange`, `compareExchange`)
- `haxe.atomic.AtomicBool` — atomic `Bool`
- `haxe.atomic.AtomicObject<T>` — atomic object reference with **Fibrix GC write barriers wired right in**, so swapping GC-managed objects across cores stays completely GC-safe

```haxe
import fiberus.Fiber;
import fiberus.Counter;
import haxe.atomic.AtomicInt;
import haxe.atomic.AtomicObject;

class Config {
	public var version:Int;
	public function new(v:Int) this.version = v;
}

class Main {
	static function main() {
		Fiber.createWorkers(3);

		var hits = new AtomicInt(0);
		var activeConfig = new AtomicObject<Config>(new Config(1));

		var jobs = 8;
		var done = Counter.create(jobs);

		Fiber.spawnMany(jobs, function(id:Int, _) {
			for (_ in 0...10000) {
				hits.add(1);
			}
			// Atomically swap in a brand-new immutable snapshot on job 4
			if (id == 4) {
				activeConfig.store(new Config(2));
			}
			done.decrement();
		}, null);

		done.waitAndDone();

		var cfg = activeConfig.load();
		Sys.println('Total hits: ${hits.load()} (expected ${jobs * 10000})');
		Sys.println('Active config version: ${cfg.version}');
	}
}
```

> **Cool pattern:** Want hot-reloadable settings or routing tables with zero reader locks? Keep them immutable and swap them via `AtomicObject<T>`. Readers call `load()` and fly right through.

---

## 3. `sys.thread` Locks That Don't Stall Your CPU

Normally, calling `mutex.acquire()` or `deque.pop(true)` puts an entire OS thread to sleep until someone unlocks it.

In Fiberus, **all the classic `sys.thread` synchronization primitives are secretly powered by fibers and `Counter`s**:

| Class | What Actually Happens When You Wait |
|-------|-------------------------------------|
| `sys.thread.Mutex` | Recursive fiber-level mutex. If someone else holds it, your **fiber** parks on a `Counter` while its OS carrier immediately runs other fibers. |
| `sys.thread.Deque<T>` | Safe double-ended queue. `pop(true)` suspends only the waiting fiber until an item shows up. |
| `sys.thread.Lock` | Counting lock with optional `wait(?timeout)`. Never blocks a carrier thread. |
| `sys.thread.Semaphore` | Fiber-aware counting semaphore. |
| `sys.thread.Condition` | Fiber-aware condition variable. |

### Let's Build a Mini Producer–Consumer Factory

Two producers toss numbers onto a `Deque`; four consumers pull them off and sum them up. When producers finish, we drop in `null` "closing time" pills so every consumer exits cleanly:

```haxe
import fiberus.Fiber;
import fiberus.Counter;
import sys.thread.Deque;
import haxe.atomic.AtomicInt;

class Main {
	static function main() {
		Fiber.createWorkers(3);

		var queue = new Deque<Null<Int>>();
		var processed = new AtomicInt(0);
		var sum = new AtomicInt(0);

		var consumers = 4;
		var producers = 2;
		var itemsPerProducer = 250;

		var consumersDone = Counter.create(consumers);
		var producersDone = Counter.create(producers);

		// Consumers: queue.pop(true) parks the FIBER, never the OS thread
		for (c in 0...consumers) {
			Fiber.spawnAny(function(_) {
				while (true) {
					var item = queue.pop(true);
					if (item == null) break; // closing time!
					sum.add(item);
					processed.add(1);
				}
				consumersDone.decrement();
			});
		}

		// Producers: toss items into the queue
		for (p in 0...producers) {
			Fiber.spawnAny(function(_) {
				for (i in 1...(itemsPerProducer + 1)) {
					queue.add(i);
				}
				producersDone.decrement();
			});
		}

		// Wait for producers, then send one null pill per consumer
		producersDone.waitAndDone();
		for (_ in 0...consumers) queue.add(null);

		consumersDone.waitAndDone();
		Sys.println('Processed ${processed.load()} items, sum = ${sum.load()}');
	}
}
```

---

## 4. Plot Twist #2: `sys.thread.Thread` Is a Fiber Too!

Have an existing Haxe library written for `sys.thread.Thread`? Bring it right over — it works out of the box:

- `Thread.create(fn)` spawns a **fiber** via `Fiber.spawnAny` (and if you haven't called `Fiber.createWorkers()` yet, the first `Thread.create` automatically spins up workers for all your CPU cores!).
- `Thread.current()` tracks the fiber's unique ID (`Fiber.currentId()`), so your `Thread` identity doesn't flicker even if the fiber migrates across carriers.
- `sendMessage()` and `readMessage(true)` ride on top of a fiber-aware `Deque`.

```haxe
import sys.thread.Thread;

class Main {
	static function main() {
		var mainThread = Thread.current();

		var worker = Thread.create("Greeter", function() {
			var name:String = Thread.readMessage(true);
			mainThread.sendMessage('Hello, $name! (from ${Thread.current().name})');
		});

		worker.sendMessage("Fiberus");
		var reply:String = Thread.readMessage(true);
		Sys.println(reply);
	}
}
```

> **One quirk to keep in your pocket:** `sys.thread.Tls<T>` is currently **per-carrier OS thread**, not per-fiber. If you want state attached to a specific fiber, pass it explicitly or stash it on `Fiber.current().userData`.

---

## 5. Quick Cheat Sheet: Which Tool Should I Grab?

| You're Building... | Grab This | Why |
|--------------------|-----------|-----|
| Fork-join jobs, game loops, data-parallel chunks, request-per-fiber servers | `fiberus.Fiber` + `fiberus.Counter` | Lowest overhead and full control (`spawnMany`, `spawnOn`, explicit worker count). |
| Portable Haxe libraries (hxcpp / HL / JVM / Fiberus) | `sys.thread.Thread`, `Mutex`, `Deque`, `Lock` | Standard Haxe API that magically becomes fiber-backed on Fiberus. |
| Counters, stop flags, hot-swapped immutable state | `haxe.atomic.AtomicInt` / `AtomicBool` / `AtomicObject` | Lock-free speed with GC barriers included. |

---

## Tiny Recap

- Fibers run in parallel across cores and can migrate between carriers whenever they suspend.
- `haxe.atomic.*` gives you lock-free primitives (with GC-safe `AtomicObject`).
- Every `sys.thread` primitive (`Mutex`, `Deque`, `Lock`, `Semaphore`, `Condition`, `Thread`) parks fibers instead of blocking OS threads.

Ready to see the real magic trick — hundreds of concurrent timers and a multi-core `io_uring` HTTP server written like plain synchronous code?

**Previous:** [02 — Multicore Work-Stealing & Job Graphs](02-multicore-job-graphs.md)  
**Next:** [04 — Non-Blocking I/O & High-Concurrency Servers](04-async-io-and-networking.md)
