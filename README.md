# Fiberus SDK

Fiberus is a fiber-based C/C++ runtime for Haxe multiprocessing. All concurrency runs on lightweight fibers (user-mode coroutines), async I/O (`io_uring` on Linux, `kqueue` on macOS, `IOCP` on Windows), with a lock-free work-stealing scheduler and an integrated generational garbage collector (Fibrix).

These releases contain our precompiled [Haxe-Compiler fork](https://github.com/fiberus-hx/haxe/tree/fiberus) with the fiberus codegen, as well as the src for the runtime as haxelib. The setup installs into a local folder (e.g. `~/.fiberus` on linux) in order to not mess with your existing Haxe installs. All you need to do is add/remove the folder from your PATH to switch back and forth. See the install scripts.

## Prerequisites

### Linux (x86_64)

- glibc >= 2.39 (ubuntu 24.04+, debian 13+, mint 22+)
- C toolchain: `apt install build-essential`
- `neko`: `apt install neko`
- runtime libraries: `apt install liburing-dev libjemalloc-dev`

### macOS (arm64)

- macOS 11+
- Xcode Command Line Tools: `xcode-select --install`
- `neko`: `brew install neko`

### Windows (x86_64)

- Windows 10/11 x64
- `llvm-mingw` (`clang++`, `llvm-ar`, `llvm-ranlib` on `PATH`)
- `neko` (on `PATH`)

## Install

Download the latest release from the Releases-Page.

### Linux / macOS

```sh
./install.sh
export PATH="$HOME/.fiberus/sdk/current/bin:$PATH"   # add to your shell profile
```

On macOS, clear the quarantine attribute on the unpacked directory if Gatekeeper blocks unsigned binaries:

```sh
xattr -dr com.apple.quarantine .
```

### Windows (PowerShell)

```powershell
.\install.ps1
```

Add `%USERPROFILE%\.fiberus\sdk\current\bin` to your user `PATH`.

The installer writes only inside `~/.fiberus` (or `%USERPROFILE%\.fiberus`). The first build writes `~/.fiberus_config.xml`. A system Haxe install (if present) is unaffected — the SDK brings its own `haxe` and a scoped `haxelib`.

## Hello world

`src/Main.hx`:

```haxe
class Main {
    static function main() Sys.println("hello fiberus");
}
```

`compile.hxml`:

```hxml
-D multithreaded
-D iouring
--fiberus bin
-cp src
-main Main
-dce full
```

Linux / macOS:

```sh
haxe compile.hxml && ./bin/Main
```

Windows:

```powershell
haxe compile.hxml; .\bin\Main.exe
```

First build compiles the runtime from source (minutes); afterwards object groups come from the compile cache at `~/.fiberus/cache` (seconds).

## Notes

- Running on Linux under docker needs `--security-opt seccomp=unconfined` and `--ulimit memlock=-1:-1` (`io_uring`).
- `-D iouring` enables the native async I/O backend on all platforms (`io_uring` on Linux, `kqueue` on macOS, `IOCP` on Windows).
- `VERSION` records the exact component commits of this SDK build.
