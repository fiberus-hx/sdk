# 01 — Getting Started & Your First Fibers

**Level:** Basic  
**Goal:** Compile your first native binary, wake up a couple of cooperative fibers, and see why people get unreasonably excited about them.

---

## 1. Hello, Native Binary!

Let's start tiny. Make a fresh folder with a `src/` directory:

```sh
mkdir hello-fiberus && cd hello-fiberus
mkdir src
```

Drop this into `src/Main.hx`:

```haxe
class Main {
	static function main() {
		Sys.println("Hello from Fiberus on " + Sys.systemName() + "!");
	}
}
```

And tell Haxe how to build it in `compile.hxml`:

```hxml
-D multithreaded
-D iouring
--fiberus bin
-cp src
-main Main
-dce full
```

Compile and run:

```sh
# Linux / macOS
haxe compile.hxml && ./bin/Main

# Windows (PowerShell)
haxe compile.hxml; .\bin\Main.exe
```

> **Quick coffee break on build #1:** The very first time you compile with the SDK, Fiberus builds its C/C++ runtime from source and tucks the compiled objects into `~/.fiberus/cache`. That first build takes a minute or two. After that? Just your changed files get rebuilt, so incremental builds fly by in a couple of seconds.

### What's Inside `compile.hxml`?

| Flag | Plain-English Translation |
|------|---------------------------|
| `--fiberus bin` | "Compile my Haxe into C, build a native binary, and put it in `bin/`." |
| `-D multithreaded` | "Let me spin up worker OS threads across multiple CPU cores later." |
| `-D iouring` | "Turn on the fast native async I/O engine (`io_uring` on Linux, `kqueue` on macOS, `IOCP` on Windows)." |
| `-cp src` / `-main Main` | "My code lives in `src/`, start at `Main.main()`." |
| `-dce full` | "Trim away any standard library code I didn't actually use." |

---

## 2. Two Fibers Walk Into a CPU Core

Here's a fun secret: your `main()` function is *already* running inside a fiber (the main fiber).

Let's spawn two more fibers with `fiberus.Fiber.spawn`, have them politely pass the microphone back and forth with `Fiber.yield()`, and ask `main()` to wait until both are done using a `fiberus.Counter`.

Replace `src/Main.hx` with:

```haxe
import fiberus.Fiber;
import fiberus.Counter;

class Main {
	static function main() {
		var done = Counter.create(2);

		Fiber.spawn(function(_) {
			for (step in 1...4) {
				Sys.println('[Fiber A] step $step');
				Fiber.yield();
			}
			done.decrement();
		});

		Fiber.spawn(function(_) {
			for (step in 1...4) {
				Sys.println('[Fiber B] step $step');
				Fiber.yield();
			}
			done.decrement();
		});

		// Pause main() until both fibers call done.decrement()
		done.waitAndDone();
		Sys.println("All fibers finished!");
	}
}
```

Compile and run (`haxe compile.hxml && ./bin/Main`). You'll see something like:

```text
[Fiber B] step 1
[Fiber A] step 1
[Fiber B] step 2
[Fiber A] step 2
[Fiber B] step 3
[Fiber A] step 3
All fibers finished!
```

*Wait — why did Fiber B go before Fiber A?* Good eye! By default, Fiberus pops newly spawned local fibers **LIFO** (last-in, first-out) because the freshest thing you spawned is usually warmest in CPU cache. Once fibers start calling `Fiber.yield()`, they switch to **FIFO** (first-in, first-out) so nobody hogs the floor.

### Meet the Cast

1. **`Counter.create(2)`** — Think of this as a tiny countdown clipboard managed by the GC. We start it at `2` because two fibers need to check in.
2. **`Fiber.spawn(fn)`** — Creates a lightweight user-mode fiber (256 KB stack with a guard page, recycled from an internal pool) and puts it in line to run. Notice the `function(_)` parameter — the runtime passes an optional argument slot (`Dynamic -> Void`).
3. **`Fiber.yield()`** — Saves the current fiber's CPU registers using hand-written assembly and swaps straight into the next ready fiber. No OS kernel trip, just a few nanoseconds.
4. **`done.waitAndDone()`** — Parks `main()` until the counter hits `0`, then marks the counter finished. And because `Counter` is GC-managed, you never have to manually destroy it.

---

## 3. So... Why Not Just Use OS Threads or `async`/`await`?

- **Why not OS threads?** Asking your OS for 10,000 threads is like inviting 10,000 people into a tiny kitchen — gigabytes of stack memory vanish and the OS scheduler spends half its life arguing about who goes next. In Fiberus, 10,000 fibers barely make the machine blink.
- **Why not `async`/`await`?** In JS, C#, or Rust, `async` is like glitter: touch it once and suddenly every caller up your stack has to be `async` too. In Fiberus, `Fiber.yield()`, `Counter.wait()`, `Sys.sleep()`, and file/network I/O are just plain synchronous function calls. Drop them inside a regular helper, a `for` loop, or a `try`/`catch` — nothing has to change its signature.

---

## Tiny Recap

- Compile with `--fiberus bin`, `-D multithreaded`, and `-D iouring`.
- `Fiber.spawn((_) -> ...)` starts a lightweight cooperative fiber.
- `Fiber.yield()` politely hands the core to the next ready fiber.
- `Counter.create(n)` + `decrement()` + `waitAndDone()` lets you wait cleanly for spawned work.

Right now everything is still dancing on a single CPU core. Curious what happens when we unlock all the other cores?

**Next:** [02 — Multicore Work-Stealing & Job Graphs](02-multicore-job-graphs.md)
