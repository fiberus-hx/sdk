# 05 — Native Performance & the Fibrix GC

**Level:** Intermediate–Advanced  
**Goal:** Discover the performance tricks Fiberus sneaks in for free, pack tight binary/float data with native types and `NativeArray`, and poke at the Fibrix generational garbage collector.

---

## 1. Cool Speedups You Get Without Lifting a Finger

Before you even think about "optimizing," Fiberus's compiler and runtime are already working quietly behind the scenes:

- **Unboxed primitive arrays:** `Array<Int>`, `Array<Float>`, `Array<Float32>`, `Array<UInt8>`, `Array<Int64>`, and friends store packed, contiguous C values — zero boxing, happy CPU caches.
- **Inline small arrays & anonymous objects:** A primitive array up to **64 bytes** or an anonymous object literal up to **64 fields** packs its payload *right inside a single GC object*. No extra `malloc`, no pointer chasing, no finalizer needed.
- **Zero-alloc string literals & smart concatenation:** String literals live in static memory (`FIB_STRING_STATIC`) and never touch the heap. Writing `"user:" + id + ":" + role` flattens into a single `fib_string_concat_n` allocation instead of creating a trail of temporary strings.
- **Automatic stack allocation:** Got a tiny helper class with only plain numeric fields (no GC pointers, no inheritance, no `@:fiberusDestruct`) that never escapes its function? Fiberus's escape analysis puts it straight on the C stack — zero GC traffic at all.
- **Fast native libraries under the hood:** `haxe.Json` runs on `simdjson`, `haxe.Utf8` on `simdutf`, `EReg` on `pcre2`, and `haxe.zip` on `miniz`.

---

## 2. Exact-Width Native Types & `NativeArray` Fast Blits

Building a binary protocol, audio mixer, image pipeline, or 3D vertex buffer? You don't have to pay 64 bits for every float or 32 bits for every pixel channel. Fiberus ships exact C numeric types under `fiberus.*`:

- Signed integers: `Int8`, `Int16`, `Int32`, `Int64`
- Unsigned integers: `UInt8`, `UInt16`, `UInt32`, `UInt64`, `SizeT`
- Floats & chars: `Float32`, `Float64`, `Char`

Need to move a chunk of `Float32` data into or out of `haxe.io.Bytes` at `memcpy` speed? `fiberus.NativeArray` gives you bounds-checked native blits (`blitFloat32`, `blitFloat32ToBytes`, `blitBytesToFloat32`):

```haxe
import fiberus.Float32;
import fiberus.UInt8;
import fiberus.NativeArray;
import haxe.io.Bytes;

class Main {
	static function main() {
		// Contiguous C float[] (4 bytes per element, half the size of Float)
		var vertices:Array<Float32> = [1.0, 2.5, -3.25, 4.0];
		var copy:Array<Float32> = [for (_ in 0...vertices.length) 0.0];

		// Bounds-checked memmove between Float32 arrays
		NativeArray.blitFloat32(copy, 0, vertices, 0, vertices.length);

		// Pack Float32s straight into raw Bytes (great for sockets or GPU uploads)
		var raw = Bytes.alloc(vertices.length * 4);
		NativeArray.blitFloat32ToBytes(raw, 0, copy, 0, copy.length);

		// And unpack raw Bytes right back into Float32s
		var unpacked:Array<Float32> = [for (_ in 0...vertices.length) 0.0];
		NativeArray.blitBytesToFloat32(unpacked, 0, raw, 0, unpacked.length);

		Sys.println('Packed ${raw.length} bytes -> unpacked[2] = ${cast(unpacked[2], Float)}');

		// Compact byte array (1 byte per element)
		var pixels:Array<UInt8> = [255, 128, 64, 0];
		Sys.println('Pixel R=${cast(pixels[0], Int)} G=${cast(pixels[1], Int)}');
	}
}
```

> **Fun compiler fact:** In C, signed integer overflow is technically undefined behavior — which would break Haxe's 32-bit wrapping `Int` semantics. Fiberus compiles everything with `-fwrapv` so your bit-twiddling and hash functions wrap just like every other Haxe target.

---

## 3. Meet Fibrix: The Generational Garbage Collector

Most objects in real programs die young — a request header, a temporary string, a short-lived iterator. **Fibrix** is designed around that fact:

1. **Per-carrier adaptive nurseries (Young Space):** Every OS carrier thread allocates fresh objects into its *own* thread-local nursery (no fighting over a global allocator lock!). Under heavy churn, nurseries automatically grow up to 4x. When a nursery fills up, a **parallel Cheney-style evacuating minor GC** copies *only* the survivors to mature space — meaning 99% dead garbage vanishes in a fraction of a millisecond.
2. **Immix-style mature space (Old Space):** Objects that stick around live inside 2 MiB superblocks (each split into 64 × 32 KB blocks and 128-byte lines) inside a reserved 256 GiB virtual address region. Big allocations (>= 4,000 bytes) go to a dedicated large-object pool.
3. **Parallel STW major GC with precise roots:** Major mark-sweep runs across all carrier threads in parallel using exact per-fiber `GCFrame` shadow stacks and compiler-generated per-class `gcLayout` tables — zero conservative stack guessing.

### Three Rules of Thumb That Pay Off Immediately

- **Don't over-engineer tiny object pools.** Short-lived per-request or per-frame objects die in the carrier-local nursery for almost nothing. Measure before pooling!
- **Watch what survives into old age.** Objects that live past a minor GC move to non-moving mature space, so keep long-lived caches reasonably bounded.
- **Don't depend on `StringMap` iteration order.** Fiberus hashes strings with SipHash-1-3 and a random per-process seed (to stop hash-flooding attacks), so map order changes every run.

---

## 4. Spying on the GC Live with `fiberus.GC`

Let's create **50,000 objects**, keep only **50** of them, and watch Fibrix's nursery shrug off the other 49,950 in sub-millisecond time:

```haxe
import fiberus.GC;

class Node {
	public var id:Int;
	public var label:String;
	public function new(id:Int, label:String) {
		this.id = id;
		this.label = label;
	}
}

class Main {
	static function main() {
		// Allocate 50,000 objects, keep only 1 in every 1,000
		var kept:Array<Node> = [];
		for (i in 0...50000) {
			var n = new Node(i, "item_" + i);
			if (i % 1000 == 0) kept.push(n);
		}

		// Trigger a minor (nursery) GC, then a full major GC
		GC.minorCollect();
		GC.collect();

		var s = GC.stats();
		Sys.println('Retained objects: ${kept.length}');
		Sys.println('Promoted on minor GC: ${s.minorObjectsEvacuated} objects (${s.minorBytesEvacuated} bytes)');
		Sys.println('Current heap: ${s.currentHeapSize} bytes (peak: ${s.peakHeapSize})');
		Sys.println('Minor GCs: ${s.minorCollections} (total ${Math.round(s.totalMinorTimeMs * 100) / 100} ms)');
		Sys.println('Major GCs: ${s.collectionCount} (total ${Math.round(s.totalGcTimeMs * 100) / 100} ms)');
	}
}
```

When you run that, you'll see something like **~112 objects promoted in ~0.14 ms** out of 50,000 allocated. That's the generational hypothesis earning its keep!

### Handy `fiberus.GC` Controls

| Call | What It Does |
|------|--------------|
| `GC.stats()` | Returns a `GCStats` snapshot (heap size, minor/major counts, evacuated objects, timings). |
| `GC.statsString()` / `GC.printStats()` | Builds or prints a neat multi-line GC report — awesome for a `/debug/gc` endpoint or dev overlay. |
| `GC.setDebug(true)` | Turns on live per-cycle GC trace logs to `stderr` (or pass `FIB_GC_DEBUG=1` in the environment). |
| `GC.setThreshold(bytes)` | Adjusts how much mature-space growth triggers a major collection (default: 64 MiB). |
| `GC.setMinorThreshold(bytes)` | Adjusts the nursery collection threshold for the calling carrier thread. |
| `GC.collect()` / `GC.minorCollect()` | Manually kick off a major or minor collection (handy between game levels or in benchmarks). |

---

## Tiny Recap

- Unboxed arrays, inline small arrays/objects, static strings, and stack allocation come built in for free.
- Use `Float32`, `UInt8`, `Int64`, and `NativeArray.blit*` when every byte and cache line counts.
- Fibrix's per-carrier nurseries eat short-lived garbage alive; use `fiberus.GC` to measure and tune when you're curious.

Ready for the final boss? In Chapter 6, we'll talk straight to C libraries, pass Haxe closures into C callbacks, pin fibers for picky C APIs, and tune Fiberus for production!

**Previous:** [04 — Non-Blocking I/O & High-Concurrency Servers](04-async-io-and-networking.md)  
**Next:** [06 — C/C++ Interop, Carrier Pinning & Production Tuning](06-native-interop-and-production.md)
