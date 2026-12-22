# 02 — Multicore Work-Stealing & Job Graphs

**Level:** Basic–Intermediate  
**Goal:** Wake up the rest of your CPU cores, watch the work-stealing scheduler balance jobs automatically, and build nested Naughty Dog-style fork-join job graphs.

---

## 1. Waking Up the Other Cores

Even with `-D multithreaded` in your `compile.hxml`, a Fiberus binary starts humbly on **1 OS carrier thread** (thread `0`, the main thread). That way tiny CLI tools don't spin up threads they never needed.

Ready to go parallel? Call `Fiber.createWorkers(n)` once at startup and watch your fibers spread across cores:

```haxe
import fiberus.Fiber;
import fiberus.Counter;

class Main {
	static function main() {
		// Add 3 worker carriers -> 4 total carriers (0 = main, 1..3 = workers)
		var workers = Fiber.createWorkers(3);
		Sys.println('Started $workers workers (${Fiber.getThreadCount()} total carriers)');

		var count = 8;
		var done = Counter.create(count);

		for (i in 0...count) {
			Fiber.spawnAny(function(_) {
				// Burn a little CPU so other carriers have time to chime in
				var sum = 0;
				for (k in 0...200000) sum += k;

				Sys.println('Job $i ran on carrier #${Fiber.getThreadId()} (sum=$sum)');
				done.decrement();
			});
		}

		done.waitAndDone();
	}
}
```

Run it a couple of times and watch the carrier IDs jump around (`#0`, `#1`, `#2`, `#3`).

> **How does Fiberus keep cores busy without a giant global lock?** Every carrier thread has its own lock-free **Chase-Lev work-stealing deque** plus an inbox. When carrier #2 runs out of its own work, it quietly sneaks over to a busier carrier's deque and *steals* a ready fiber off the back. It's like having polite coworkers who grab tickets off your pile the second their own desk is clear.

---

## 2. Five Ways to Spawn a Fiber (Pick Your Flavor)

Not all work looks the same, so Fiberus gives you five spawn tools:

| Method | What It Does | Reach For It When... |
|--------|--------------|----------------------|
| `Fiber.spawn(fn)` | Pushes onto the **current carrier's** local deque (still stealable by idle carriers). | Spawning small child jobs or recursive divide-and-conquer that love staying warm in cache. |
| `Fiber.spawnAny(fn)` | **Power of Two Choices:** peeks at two random carriers and picks the less crowded one. | Handling independent tasks like incoming network connections or uneven jobs. |
| `Fiber.spawnOn(threadId, fn)` | Drops the fiber straight into `threadId`'s inbox (`0` = main, `1..N` = workers). | Setting up per-core tasks (like one accept loop per carrier). |
| `Fiber.spawnMany(count, (i, args) -> ..., args)` | Batched round-robin fan-out across all carriers in one shot. | Crunching data-parallel chunks ("run 16 slices in parallel!") with minimal overhead. |
| `Fiber.spawnWithStack(bytes, fn)` | Same as `spawn`, with a custom stack size (min 64 KB; default 256 KB). | Deep recursion or C calls that want extra stack elbow room. |

---

## 3. Crunching Primes in Parallel with `Fiber.spawnMany`

Let's put `Fiber.spawnMany` to work by counting all prime numbers up to 500,000 across 16 parallel chunks:

```haxe
import fiberus.Fiber;
import fiberus.Counter;

class Main {
	static function isPrime(n:Int):Bool {
		if (n < 2) return false;
		if (n == 2) return true;
		if ((n & 1) == 0) return false;
		var d = 3;
		while (d * d <= n) {
			if (n % d == 0) return false;
			d += 2;
		}
		return true;
	}

	static function main() {
		Fiber.createWorkers(3); // 4 carriers total

		var limit = 500000;
		var chunks = 16;
		var chunkSize = Std.int(limit / chunks);

		// Each chunk writes only to its own slot — zero locks needed!
		var partialCounts = [for (_ in 0...chunks) 0];
		var done = Counter.create(chunks);

		var t0 = haxe.Timer.stamp();

		Fiber.spawnMany(chunks, function(chunkIdx:Int, _) {
			var start = chunkIdx * chunkSize;
			var end = (chunkIdx == chunks - 1) ? limit : start + chunkSize;
			var localCount = 0;
			for (n in start...end) {
				if (isPrime(n)) localCount++;
			}
			partialCounts[chunkIdx] = localCount;
			done.decrement();
		}, null);

		done.waitAndDone();

		var total = 0;
		for (c in partialCounts) total += c;
		var elapsedMs = Math.round((haxe.Timer.stamp() - t0) * 1000);

		Sys.println('Found $total primes below $limit in ${elapsedMs}ms across ${Fiber.getThreadCount()} carriers');
	}
}
```

Try changing `Fiber.createWorkers(3)` to `0` and comparing the timing!

Notice why we sliced the range into **16 chunks** even though we only have **4 carriers**: bigger numbers take longer to test for primality than small ones, so the last chunks are heavier than the first. Because fibers are so cheap, you can freely split work into *more chunks than CPU cores* and let the work-stealing scheduler automatically hand leftover chunks to whichever carrier finishes early — no manual thread pool required.

*(Side note: writing each fiber's result once to its own `partialCounts[chunkIdx]` slot is a classic general parallel-programming habit — same as with OS threads — to avoid locking or hammering an atomic counter inside the inner loop.)*

---

## 4. Nested Job Graphs Without Thread-Pool Deadlocks

If you've ever watched Christian Gyrling's famous GDC 2015 talk on Naughty Dog's fiber engine, this is the party trick that makes fibers shine.

In a classic OS thread pool, if a worker thread spawns child jobs and blocks waiting for them, you can easily run out of threads and deadlock. In Fiberus, `c.waitAndDone()` **parks the parent fiber off the carrier**, so the *exact same carrier* immediately turns around and executes the child jobs!

Let's mock up a tiny 3-stage game frame:
- **Stage 1:** Physics and Animation run side by side, each fanning out their own sub-jobs.
- **Stage 2:** Once *both* finish, Culling & Skinning fans out 8 sub-jobs.
- **Stage 3:** Render!

```haxe
import fiberus.Fiber;
import fiberus.Counter;

class Main {
	static function runStage(name:String, subJobs:Int) {
		var c = Counter.create(subJobs);
		Fiber.spawnMany(subJobs, function(i:Int, _) {
			// Pretend we're updating bones or colliding triangles
			var acc = 0;
			for (k in 0...50000) acc += (k ^ i);
			c.decrement();
		}, null);
		c.waitAndDone();
		Sys.println('  finished $name ($subJobs sub-jobs) on carrier #${Fiber.getThreadId()}');
	}

	static function main() {
		Fiber.createWorkers(3);

		Sys.println("Frame start");

		// Stage 1: Physics and Animation run concurrently, each spawning sub-jobs
		var stage1 = Counter.create(2);
		Fiber.spawnAny((_) -> {
			runStage("Physics", 4);
			stage1.decrement();
		});
		Fiber.spawnAny((_) -> {
			runStage("Animation", 4);
			stage1.decrement();
		});
		stage1.waitAndDone();

		// Stage 2: Runs only after both Physics and Animation finish
		runStage("Culling & Skinning", 8);

		// Stage 3: Ship the frame!
		Sys.println("Frame rendered!");
	}
}
```

Look how readable that is — no futures, no `.then()` chains, no callback soup. Just plain top-to-bottom Haxe that scales across every core.

---

## 5. What About Tight Infinite-ish Loops?

Since fibers are cooperative (no OS timer ripping the rug out mid-instruction), you might wonder: *"Wait — if one fiber gets stuck in a giant math loop, does it freeze the GC?"*

Nope! The Fiberus compiler quietly plants lightweight safepoint checks on loop back-edges (every `FIB_YIELD_STRIDE` iterations), so garbage collection can always catch a tight loop cleanly. That said, if you write a long-running compute loop that shares carriers with interactive tasks, tossing in an occasional `Fiber.yield()` every few thousand iterations keeps things feeling snappy.

---

## Tiny Recap

- Call `Fiber.createWorkers(n)` once at startup to run across multiple CPU cores.
- Pick your spawn weapon: `spawn` (local), `spawnAny` (least loaded), `spawnOn` (specific carrier), `spawnMany` (batched fan-out), or `spawnWithStack` (custom stack).
- Nest `Counter` wait-chains as deep as you like — parking a fiber never stalls an OS thread.

Now, what happens when two fibers on *different* cores want to touch the *same* data? Let's make sure we don't invent a race condition!

**Previous:** [01 — Getting Started & Your First Fibers](01-getting-started.md)  
**Next:** [03 — Synchronization, Atomics & `sys.thread`](03-sync-and-standard-threading.md)
