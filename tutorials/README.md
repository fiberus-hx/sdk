# Fiberus Tutorials

So you've downloaded the **Fiberus SDK** and you're wondering: *what is this thing, and why should I care?*

Fair question. Grab a coffee, pop open a terminal, and let's find out together. These six short guides start from "hello world" and work all the way up to multi-core job graphs, non-blocking network servers, generational GC tinkering, and talking directly to C.

**Only prerequisite:** You've installed the Fiberus SDK (`./install.sh` on Linux/macOS or `.\install.ps1` on Windows) and `~/.fiberus/sdk/current/bin` is on your `PATH`.

---

## Wait — What Makes Fiberus Special?

Fiberus is a native C/C++ target for [Haxe](https://haxe.org) built around a slightly rebellious idea: **what if concurrency just felt like normal code?**

- **No `async`/`await` glitter.** Ever added one `async` keyword and watched it infect half your codebase? In Fiberus, there is no function coloring and no callback pyramid. When a fiber reads a file, waits on a socket, sleeps, or waits for a lock, only the *fiber* takes a nap — its OS thread immediately hops onto another fiber and keeps working.
- **A Naughty Dog-style job system right out of the box.** Spawn thousands of lightweight fibers and wire them into fork-join task graphs using GC-managed `Counter`s over a lock-free work-stealing scheduler.
- **Your favorite Haxe stdlib APIs come along for the ride.** `sys.io.File`, `sys.net.Socket`, `sys.ssl.Socket`, `sys.io.Process`, `Sys.sleep`, `sys.thread.*`, `haxe.atomic.*`, `haxe.Json` (`simdjson`), `EReg` (`pcre2`), and `haxe.zip` (`miniz`) all work natively and play nice with fibers.
- **Native C speed without the C headaches.** Unboxed primitive arrays, inline small arrays and objects, zero-allocation string literals, stack allocation via escape analysis, a parallel generational garbage collector (**Fibrix**), and direct C/C++ interop when you want to pop the hood.

---

## The Tour

| # | Chapter | Vibe | What We'll Poke At |
|---|---------|------|--------------------|
| 1 | [Getting Started & Your First Fibers](01-getting-started.md) | Basic | SDK check, `compile.hxml`, `Fiber.spawn`, `Fiber.yield`, and `Counter` |
| 2 | [Multicore Work-Stealing & Job Graphs](02-multicore-job-graphs.md) | Basic–Intermediate | Lighting up every CPU core with `Fiber.createWorkers`, `spawnMany`, and nested fork-join graphs |
| 3 | [Synchronization, Atomics & `sys.thread`](03-sync-and-standard-threading.md) | Intermediate | Why fibers teleport between threads, lock-free `haxe.atomic.*`, and `sys.thread` without thread stalls |
| 4 | [Non-Blocking I/O & High-Concurrency Servers](04-async-io-and-networking.md) | Intermediate | 200 timers on 2 threads, `io_uring`/`kqueue`/`IOCP`, `FD` + `SO_REUSEPORT`, and graceful `Signal.wait()` |
| 5 | [Native Performance & the Fibrix GC](05-performance-and-gc.md) | Intermediate–Advanced | Free compiler tricks, `Float32`/`UInt8` + `NativeArray`, and spying on the Fibrix GC |
| 6 | [C/C++ Interop, Carrier Pinning & Production Tuning](06-native-interop-and-production.md) | Advanced | Calling C, auto-trampoline callbacks, `@:fiberusDestruct`, carrier pinning, and `FIBERUS_PROFILE` |

---

## 5-Second Sanity Check

Before diving in, make sure the SDK's `haxe` binary answers when you call:

```sh
haxe --version
```

All good? Let's build something in **[01 — Getting Started & Your First Fibers](01-getting-started.md)**.
