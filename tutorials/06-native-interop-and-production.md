# 06 — C/C++ Interop, Carrier Pinning & Production Tuning

**Level:** Advanced  
**Goal:** Call C libraries directly from Haxe (even with callbacks!), keep the moving GC happy across C boundaries, keep thread-picky C libraries from panicking, and tune Fiberus for games vs. servers in production.

---

## 1. Talking Straight to C (No FFI Tax)

Since Fiberus compiles directly to C, calling a C library isn't a slow foreign-function bridge — it's just a normal C function call. Five Haxe metadata tags do almost all the heavy lifting:

| Metadata | Goes On | What It Does |
|----------|---------|--------------|
| `@:include("foo.h")` | `extern class` | Drops `#include "foo.h"` into the generated C. |
| `@:sourceFile("native/foo.c")` | `extern class` | Compiles and links `foo.c` (relative to your `.hx` file) and automatically adds its folder to the include search path. |
| `@:native("c_symbol")` | class / method | Maps your Haxe class or function to an exact C type or symbol name. |
| `@:structAccess` | `extern class` | Reads/writes fields through a C struct pointer (`ptr->field`). |
| `@:buildXml(...)` | `extern class` | Passes extra `<compilerflag>` or `<lib>` options to the C/C++ toolchain for external libraries. |

### Let's Wire Up a Tiny C Library + Haxe Callback

Create `src/native/fast_calc.h`:

```c
#ifndef FAST_CALC_H
#define FAST_CALC_H

#include <stdint.h>

typedef struct Vec2C {
	float x;
	float y;
} Vec2C;

Vec2C* vec2_create(float x, float y);
void vec2_free(Vec2C* v);
float vec2_length_sq(Vec2C* v);
int32_t run_with_callback(int32_t n, int32_t (*cb)(int32_t));

#endif
```

Create `src/native/fast_calc.c`:

```c
#include <stdlib.h>
#include "fast_calc.h"

Vec2C* vec2_create(float x, float y) {
	Vec2C* v = (Vec2C*)malloc(sizeof(Vec2C));
	v->x = x;
	v->y = y;
	return v;
}

void vec2_free(Vec2C* v) { free(v); }

float vec2_length_sq(Vec2C* v) {
	return v->x * v->x + v->y * v->y;
}

int32_t run_with_callback(int32_t n, int32_t (*cb)(int32_t)) {
	int32_t total = 0;
	for (int32_t i = 1; i <= n; i++) {
		total += cb(i);
	}
	return total;
}
```

Now call both the struct functions *and* pass a real Haxe closure (capturing a local variable!) into C from `src/Main.hx`:

```haxe
import fiberus.Float32;

@:native("Vec2C*")
@:structAccess
@:include("fast_calc.h")
extern class Vec2Ptr {
	var x:Float32;
	var y:Float32;
}

@:include("fast_calc.h")
@:sourceFile("native/fast_calc.c")
extern class FastCalc {
	@:native("vec2_create")
	static function create(x:Float32, y:Float32):Vec2Ptr;

	@:native("vec2_free")
	static function free(v:Vec2Ptr):Void;

	@:native("vec2_length_sq")
	static function lengthSq(v:Vec2Ptr):Float32;

	// A Haxe function parameter automatically generates a GC-safe C trampoline
	// and implies @:gcBlocking!
	@:native("run_with_callback")
	static function runWithCallback(n:Int, cb:Int -> Int):Int;
}

class Main {
	static function main() {
		var v = FastCalc.create(3.0, 4.0);
		Sys.println('Vec2(${cast(v.x, Float)}, ${cast(v.y, Float)}) lenSq=${cast(FastCalc.lengthSq(v), Float)}');
		FastCalc.free(v);

		var factor = 10;
		var sum = FastCalc.runWithCallback(4, (i) -> i * factor);
		Sys.println('C callback trampoline sum = $sum'); // (1+2+3+4)*10 = 100
	}
}
```

Compile and run — Fiberus compiles `fast_calc.c` right alongside your Haxe code, generates a C trampoline for `(i) -> i * factor`, and prints `Vec2(3, 4) lenSq=25` and `C callback trampoline sum = 100`. Not bad for 40 lines!

---

## 2. Four Golden GC Safety Rules When Crossing Into C

Because Fibrix is a **moving generational GC** with **stop-the-world rendezvous**, playing nice with C takes just four habits:

### 1. Mark slow or blocking C calls with `@:gcBlocking`
If a C function blocks on a socket, sleeps, waits on a C mutex, or crunches data for 200 ms, another carrier starting a GC cycle would sit around waiting for your thread to reach a safepoint.

Slap `@:gcBlocking` on the extern method:

```haxe
@:gcBlocking
@:native("heavy_c_decode")
static function decode(ptr:MyBufPtr, len:Int):Int;
```

Fiberus automatically wraps the call in a **GC-free zone** (`GC.enterUnsafe()` / `GC.exitUnsafe()`). While inside, the GC can run whenever it wants without waiting for you — just promise **never to allocate or touch GC-managed Haxe objects while inside a GC-free zone**. (For manual inline C blocks, you can call `fiberus.GC.enterUnsafe()` / `GC.exitUnsafe()` yourself.)

> **Magic callback bonus:** Any `@:native` method that accepts a Haxe function (`cb:Int -> Int`) automatically implies `@:gcBlocking` and emits a trampoline that steps *out* of the GC-free zone to invoke your closure, then steps right back *in* when returning to C.

### 2. Don't stash a primitive array's raw `arr->data` pointer across a GC safepoint
Remember from [Tutorial 5](05-performance-and-gc.md): small primitive arrays (<= 64 bytes) live *inline* inside the GC object, which can move during minor evacuation. If a blocking C function needs a stable raw byte buffer, pass `haxe.io.Bytes` (which is `malloc`-backed).

### 3. Let the GC clean up C handles with `@:fiberusDestruct`
Tired of remembering to call `.free()`? Attach `@:fiberusDestruct("fieldName", "cFreeFunction")` to your Haxe wrapper class and register each instance in its constructor:

```haxe
@:fiberusDestruct("handle", "vec2_free")
class ManagedVec2 {
	var handle:Vec2Ptr;

	public function new(x:Float32, y:Float32) {
		handle = FastCalc.create(x, y);
		untyped __fiberus__("gc_register_finalizable(", this, ")");
	}

	public function lengthSq():Float {
		return cast(FastCalc.lengthSq(handle), Float);
	}
}
```

When `ManagedVec2` becomes unreachable, Fibrix calls `vec2_free(this->handle)` and nulls the pointer automatically. *(Keep destructor functions pure C cleanup only — no allocating Haxe objects inside a finalizer!)*

### 4. Root Haxe objects hidden inside C `void*` pointers
If you tuck a Haxe closure or object into a C `void* userdata` where no Haxe variable points to it anymore, tell Fibrix not to sweep it away:

```haxe
fiberus.GC.registerPendingRoot(myObj);
// ... later, once C lets go of it ...
fiberus.GC.unregisterPendingRoot(myObj);
```

---

## 3. Taming Thread-Picky C Libraries with `Fiber.pinToCurrentCarrier()`

Most Haxe code happily teleports between CPU cores whenever a fiber suspends.

Some C libraries, however, **really hate waking up on a different OS thread** — think OpenGL/Vulkan contexts, certain SQLite/OpenSSL modes, or anything keeping secret OS thread-local state.

When you need a fiber to stay glued to its current OS carrier across yields or async I/O, wrap that section with `Fiber.pinToCurrentCarrier()` and `Fiber.unpin()`:

```haxe
import fiberus.Fiber;

function runWithThreadBoundCContext() {
	Fiber.pinToCurrentCarrier();
	try {
		// Even if this fiber yields or awaits async I/O inside here,
		// the scheduler promises to resume it on the EXACT same OS thread.
		doThreadBoundWork();
	} catch (e:Dynamic) {
		Fiber.unpin();
		throw e;
	}
	Fiber.unpin();
}
```

Remember to call `Fiber.unpin()` as soon as you're done so the work-stealing scheduler can balance your fiber freely again.

---

## 4. Production Tuning & Diagnostics

### Pick Your Scheduler Personality (`FIBERUS_PROFILE`)

Fiberus reads scheduler tuning from environment variables **right at startup** (before `main()` runs — set them in your shell, systemd unit, or Dockerfile; calling `Sys.putEnv()` from Haxe is already too late):

| Environment Variable | Values | Best Match |
|----------------------|--------|------------|
| `FIBERUS_PROFILE=latency` *(default)* | `latency` / `game` | **Games, engines, interactive frame loops.** Spins briefly (100 µs default) probing inboxes, other carriers' deques, and I/O completions so fork-join stages wake up in microseconds. |
| `FIBERUS_PROFILE=server` | `server` / `throughput` | **HTTP, API, and database servers.** Parks idle carriers sooner so each wake harvests a batch of `io_uring` completions with tiny idle CPU and crisp p99 tail latency. |
| `FIBERUS_IDLE_MODE` | `low` / `medium` *(default)* / `high` | Nudges spin aggressiveness up or down inside the chosen profile. |
| `FIBERUS_NO_IOURING=1` | unset / `1` | Switches Linux from `io_uring` to the `epoll` fallback (handy in strict containers or under `rr`). |

Launching a server? Just one env var:

```sh
FIBERUS_PROFILE=server ./bin/Main
```

### Running Inside Docker (Linux `io_uring`)

Docker's default seccomp policy blocks `io_uring` syscalls. Either pass the flags below, or run with `FIBERUS_NO_IOURING=1` to use `epoll`:

```sh
docker run --security-opt seccomp=unconfined --ulimit memlock=-1:-1 my-fiberus-app
```

### X-Ray Vision: Debugging & Profiling Build Flags

Curious what your binary is doing under the hood? Add any of these to `haxe compile.hxml`:

| Flag | What You Get |
|------|--------------|
| `-debug` | Debug symbols (`-g`) and unoptimized C for `gdb` / `lldb`. |
| `-D FIBERUS_DEBUG` | Live GC and runtime trace logs on `stderr`. |
| `-D FIBERUS_DEBUG_FIBERS` | Detailed fiber spawn/switch/park tracing. |
| `-D FIBERUS_ASAN` | AddressSanitizer + UBSan (automatically swaps out jemalloc). Run with `ASAN_OPTIONS=detect_leaks=0:detect_stack_use_after_return=0`. |
| `-D FIBERUS_ALLOC_CENSUS` | Samples allocations by class and call stack so you can hunt down allocation hotspots. |
| `-D FIBERUS_NO_JEMALLOC=1` | Links system `malloc` instead of `jemalloc` on Linux. |

### Clearing the Compile Cache

Changed a C header or switched major build flags and want a squeaky-clean runtime rebuild?

```sh
haxelib run fiberus cache clear
```

*(Tip: run builds one at a time when clearing the cache — two concurrent cache-clearing builds will step on each other's toes.)*

---

## That's a Wrap!

You just went from `Hello from Fiberus!` all the way to work-stealing multi-core job graphs, non-blocking `io_uring` servers, generational GC introspection, and safe C/C++ interop.

Where to poke around next?
- Jump back to the [Tutorial Index](README.md) whenever you want a quick refresher.
- Browse the `fiberus.*` standard library definitions (`Fiber`, `Counter`, `GC`, `Signal`, `NativeArray`, `FD`, `OpenFlags`, `Timer`) inside your SDK to discover the full API surface.
- Now go build something ridiculously concurrent!
