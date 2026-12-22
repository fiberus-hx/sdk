# 04 — Non-Blocking I/O & High-Concurrency Servers

**Level:** Intermediate  
**Goal:** Watch synchronous-looking Haxe code secretly drive `io_uring` / `kqueue` / `IOCP`, run 200 sleeping fibers in 100 milliseconds on 2 threads, and build a real multi-core HTTP server with graceful shutdown.

---

## 1. Synchronous Code With an Async Engine Under the Hood

Here is where Fiberus starts feeling like a cheat code.

When you compile with `-D iouring`, every carrier thread gets its own native async I/O loop:

- **Linux:** `io_uring` (4096-entry ring, with an automatic `epoll` fallback via `FIBERUS_NO_IOURING=1`)
- **macOS:** `kqueue`
- **Windows:** `IOCP`

Whenever a fiber reads a file, accepts a socket, waits for bytes, takes a nap, or waits for a child process, Fiberus hands the request to the kernel and **suspends just that fiber**. The OS carrier thread immediately moves on to another ready fiber. The moment the kernel taps Fiberus on the shoulder ("hey, those bytes arrived!"), your fiber wakes up right on the next line of code.

And the best part? **Ordinary Haxe stdlib calls already do this automatically:**
- `Sys.sleep(sec)` and `fiberus.io.Timer.sleep(ms)`
- `sys.io.File`, `FileInput`, `FileOutput`
- `sys.net.Socket` and `sys.net.UdpSocket`
- `sys.ssl.Socket` (mbedTLS 3.6 LTS wired straight into async BIO)
- `sys.io.Process` (fiber-friendly child waiting via `pidfd` + `io_uring` on Linux)

---

## 2. Don't Believe It? Let's Test 200 Timers on 2 Threads

If `Timer.sleep(100)` blocked an OS thread, 200 sleeps on 2 threads would take **10 full seconds**. Let's see how long Fiberus takes:

```haxe
import fiberus.Fiber;
import fiberus.Counter;
import fiberus.io.Timer;

class Main {
	static function main() {
		Fiber.createWorkers(1); // just 2 OS threads total

		var count = 200;
		var done = Counter.create(count);
		var t0 = haxe.Timer.stamp();

		for (i in 0...count) {
			Fiber.spawnAny(function(_) {
				Timer.sleep(100); // suspends ONLY this fiber for 100 ms
				done.decrement();
			});
		}

		done.waitAndDone();
		var elapsedMs = Math.round((haxe.Timer.stamp() - t0) * 1000);
		Sys.println('$count concurrent 100ms timers finished in ${elapsedMs}ms on ${Fiber.getThreadCount()} threads');
	}
}
```

Run it and grin:

```text
200 concurrent 100ms timers finished in 101ms on 2 threads
```

All 200 timers slept in parallel and finished together in ~101 ms — no event-loop callbacks, no promises, no `await`.

---

## 3. Effortless Echo Server with `sys.net.Socket`

Writing a concurrent TCP server with standard `sys.net.Socket` feels almost unfairly simple:

```haxe
import fiberus.Fiber;
import sys.net.Host;
import sys.net.Socket;

class Main {
	static function handleClient(client:Socket) {
		try {
			var line = client.input.readLine();
			client.output.writeString('echo: $line\n');
			client.output.flush();
		} catch (_:Dynamic) {}
		client.close();
	}

	static function main() {
		Fiber.createWorkers(3);

		var server = new Socket();
		server.bind(new Host("127.0.0.1"), 9000);
		server.listen(128);
		Sys.println("Listening on 127.0.0.1:9000");

		while (true) {
			var client = server.accept(); // suspends fiber until someone knocks
			Fiber.spawnAny((_) -> handleClient(client));
		}
	}
}
```

Poke it from another terminal with `echo "hi fiberus" | nc 127.0.0.1 9000`. Even if 5,000 clients connect and linger, they're just 5,000 parked fibers — your 4 OS threads barely break a sweat.

---

## 4. Popping the Hood: `fiberus.io.FD`, `SO_REUSEPORT` & `Signal.wait()`

Curious how Fiberus pushes serious HTTP throughput (like in its built-in server benchmarks and `warp10`)? Drop one level down to `fiberus.io.FD` and `fiberus.io.OpenFlags`. That unlocks three neat tricks:

1. **One `SO_REUSEPORT` accept loop per carrier:** Spawn an accept fiber on every carrier (`Fiber.spawnOn(tid, ...)`), each with its own listening socket on the same port. The OS kernel load-balances incoming connections across all cores for you.
2. **Direct `Bytes` I/O + `FD.poll` timeouts:** `FD.recv` and `FD.send` transfer straight into your `haxe.io.Bytes` buffer (GC-rooted across suspension), and `FD.poll(fd, OpenFlags.POLLIN, timeoutMs)` gives you clean per-socket timeouts.
3. **Polite shutdowns with `fiberus.Signal.wait()`:** Park a watchdog fiber waiting for `SIGINT` (Ctrl+C) or `SIGTERM` so your server can wrap up cleanly instead of crashing out mid-request.

Here's a complete multi-core HTTP server you can run right now:

```haxe
import fiberus.Fiber;
import fiberus.Signal;
import fiberus.io.FD;
import fiberus.io.OpenFlags;
import haxe.atomic.AtomicBool;
import haxe.io.Bytes;

class Main {
	static final PORT = 8080;
	static final WORKERS = 4; // total carriers
	static var stopping = new AtomicBool(false);
	static var listenFds:Array<Int> = [];

	static function handleConnection(clientFd:Int) {
		FD.setsockopt(clientFd, OpenFlags.IPPROTO_TCP, OpenFlags.TCP_NODELAY, 1);

		var buf = Bytes.alloc(4096);
		// Give the client up to 5 seconds to say hello
		var ready = FD.poll(clientFd, OpenFlags.POLLIN, 5000);
		if (ready > 0 && (ready & (OpenFlags.POLLERR | OpenFlags.POLLHUP)) == 0) {
			var n = FD.recv(clientFd, buf, 0, buf.length, 0);
			if (n > 0) {
				var body = "Hello from Fiberus!\n";
				var resp = Bytes.ofString(
					'HTTP/1.1 200 OK\r\n'
					+ 'Content-Length: ${body.length}\r\n'
					+ 'Content-Type: text/plain\r\n'
					+ 'Connection: close\r\n\r\n'
					+ body
				);
				var sent = 0;
				while (sent < resp.length) {
					var w = FD.send(clientFd, resp, sent, resp.length - sent, 0);
					if (w <= 0) break;
					sent += w;
				}
			}
		}
		FD.close(clientFd);
	}

	static function acceptLoop(threadId:Int) {
		var fd = FD.socket(OpenFlags.AF_INET, OpenFlags.SOCK_STREAM, 0);
		if (fd < 0) return;

		FD.setsockopt(fd, OpenFlags.SOL_SOCKET, OpenFlags.SO_REUSEADDR, 1);
		FD.setsockopt(fd, OpenFlags.SOL_SOCKET, OpenFlags.SO_REUSEPORT, 1);

		if (FD.bind(fd, "0.0.0.0", PORT) < 0 || FD.listen(fd, 1024) < 0) {
			FD.close(fd);
			return;
		}
		listenFds[threadId] = fd;

		while (!stopping.load()) {
			// Short poll timeout so each carrier notices `stopping` quickly
			var ready = FD.poll(fd, OpenFlags.POLLIN, 250);
			if (ready <= 0) continue;

			var res = FD.accept(fd);
			if (res.fd >= 0) {
				var clientFd = res.fd;
				Fiber.spawnAny((_) -> handleConnection(clientFd));
			}
		}
		FD.close(fd);
	}

	static function main() {
		Fiber.createWorkers(WORKERS - 1);
		var carriers = Fiber.getThreadCount();
		listenFds = [for (_ in 0...carriers) -1];

		// Watchdog fiber: wakes up when you hit Ctrl+C or send SIGTERM
		Fiber.spawnAny(function(_) {
			var sig = Signal.wait();
			Sys.println('\nReceived signal $sig — shutting down...');
			stopping.store(true);
		});

		Sys.println('HTTP server listening on http://127.0.0.1:$PORT ($carriers carriers, SO_REUSEPORT)');
		Sys.println("Press Ctrl+C to stop gracefully.");

		for (tid in 1...carriers) {
			Fiber.spawnOn(tid, (_) -> acceptLoop(tid));
		}
		acceptLoop(0);
	}
}
```

Hit it with `curl http://127.0.0.1:8080/`, then press `Ctrl+C` and watch all four carriers pack up and exit cleanly!

> **Bonus nice-to-have:** On Linux, Fiberus automatically bumps `RLIMIT_NOFILE` up to the hard limit at startup so high-connection servers don't trip over the classic 1024-fd limit. And when running a server in production, flip on `FIBERUS_PROFILE=server` (more on that in [Tutorial 6](06-native-interop-and-production.md)).

---

## Tiny Recap

- `-D iouring` gives you `io_uring` (Linux), `kqueue` (macOS), or `IOCP` (Windows) behind plain synchronous Haxe code.
- `Timer.sleep`, `Sys.sleep`, `sys.io.File`, `sys.net.Socket`, `sys.ssl.Socket`, and `sys.io.Process` all suspend fibers instead of OS threads.
- `fiberus.io.FD` + `SO_REUSEPORT` + `FD.poll` + `Signal.wait()` gives you full-speed, gracefully-stoppable servers in ~100 lines.

Next up: ever wondered what Fiberus actually does to your arrays, strings, and objects to make them fly — and how its generational GC works? Let's peek inside!

**Previous:** [03 — Synchronization, Atomics & `sys.thread`](03-sync-and-standard-threading.md)  
**Next:** [05 — Native Performance & the Fibrix GC](05-performance-and-gc.md)
