---
title: Limbo for Go programmers
description: What Limbo does that Go can't, how Go maps onto it, and five differences to watch for.
sidebar:
  order: 3
---

Limbo and Go share an ancestor (Rob Pike and Ken Thompson worked on both), so
if you write Go, the concurrency model will feel like home. The differences are
mostly in Limbo's favour, and they are the reason InferNode works the way it
does.

## What Limbo gives you that Go doesn't

**One build for every machine.** Limbo compiles to Dis, a portable bytecode,
not to a native binary. The same `.dis` file runs on macOS, Linux, Windows,
Android and iOS, and on a Raspberry Pi or a RISC-V board with no operating
system underneath. On bare-metal ARM64 and RISC-V it is compiled just in time. There is
no cross-compiler and no per-platform build matrix.

**Code loaded at runtime, from anywhere.** A module is loaded by path with
`load`, when the program asks for it. That path can be on another machine:
mount a laptop's `/dis` on a Pi, and the Pi runs the laptop's latest build the
next time the module loads, with nothing copied or reinstalled. Interfaces are
type-checked at load time, so a mismatched module is refused rather than
crashing later.

**The namespace chooses the implementation.** Because loading a module is
opening a file, which implementation a program gets depends on what is bound
at that path in its namespace. You can swap in a test double, a remote
service or a restricted version without changing the program. It also means
module access is a capability, granted or withheld like any other file.

**No collector pauses.** Memory is reference-counted, so most of it is freed
the moment the last reference goes. A small incremental collector handles
cycles in bounded steps between time slices. That keeps latency even for
sensors, audio and control loops.

**Sum types.** A `pick` ADT is a tagged union with a closed set of variants,
and a `pick` statement takes it apart by variant. Go has no equivalent; the
nearest is an interface and a type switch, which any type can join.

**Lists and tuples built in.** `list of T` with `hd`, `tl` and `::` covers
most of what you would reach for a slice-and-append loop to do, and tuples are
ordinary values: functions return them, and `(n, err) := f()` takes them apart.

**One language, top to bottom.** The shell, the window system and Veltro are
all written in Limbo, so the code you read to understand the system is the
same kind of code you write to extend it.

## The mapping

| Go | Limbo | Notes |
|---|---|---|
| `go f(x)` | `spawn f(x)` | Preemptively scheduled Dis threads |
| `ch := make(chan int)` | `ch := chan of int` | Unbuffered by default |
| `make(chan int, 8)` | `ch := chan[8] of int` | Buffered |
| `ch <- v` / `v := <-ch` | `ch <-= v` / `v := <-ch` | |
| `select { case … }` | `alt { v := <-ch => … }` | `alt` predates `select` |
| package | module: `.m` interface + `.b` implementation | Like a header, but typed and checked |
| `import "x"` | `include "x.m";` then `x = load X X->PATH;` | Explicit, at runtime |
| `struct` | `adt` | Can carry methods |
| `interface` + type switch | `pick` (tagged union) | Closed set of variants, not structural |
| `x := 5` | `x := 5` | Same type-inferring declaration |
| `func f() (int, error)` | `f(): (int, string)` | Error is conventionally a string; `nil` means ok |
| `panic` / `recover` | `raise "fail:…"` / `exception` blocks | Exception strings matched by pattern |
| slices | `array of byte`, sliced `a[1:5]` | Also `list of T` with `hd`/`tl`/`::` |
| `range` | `for(l := lst; l != nil; l = tl l)` | No range statement |
| `int64` | `big` | `int` is 32-bit |
| `rune` | `int` | Strings index to code points as `int` |

## Modules are the load-bearing difference

A Limbo program is a set of modules linked **at runtime** with `load`, each
declaring a `PATH` constant naming its compiled `.dis` file:

```limbo
include "sys.m";
    sys: Sys;

init(nil: ref Draw->Context, args: list of string)
{
    sys = load Sys Sys->PATH;
    sys->print("hello\n");
}
```

`load` returning `nil` is a real and common failure — check it.

The explicitness is what makes runtime loading and namespace-chosen
implementations possible (see above). It is the same mechanism as everything
else in [Namespaces](/docs/concepts/namespaces/).

## Concurrency

A worker sends its result on a channel, and `alt` waits for either the result or
a timeout:

```limbo
worker(results: chan of string)
{
    results <-= "done";
}

init(…)
{
    results := chan of string;
    spawn worker(results);
    alt {
    r := <-results =>
        sys->print("%s\n", r);
    <-timeout =>
        sys->print("timed out\n");
    }
}
```

## Five differences to watch for

**`>>` is a logical shift.** In Go you sign-extend with `(x << n) >> n`. In Limbo
`>>` does not sign-extend, so that idiom silently produces the wrong value.
Sign-extend explicitly, for example `if(x > 128) x -= 256;` for a byte. This has caused
real bugs in this tree.

**No `defer`.** Clean up at exit points, or structure with a single return path.
`{ … } exception e { … }` exists for the error path.

**`int` is 32 bits.** Use `big` for 64-bit values, and mind the conversions:
they are explicit (`big x`, `int b`).

**`spawn` is cheap, not free.** Dis threads cost more to create than goroutines,
though channel operations are comparably fast. Spawn for structure, not per
datum.

**Errors are strings by convention.** `nil` means success; fallible functions
return `(result, string)` or raise `"fail:reason"`. `%r` prints the last system
error:

```limbo
sys->fprint(sys->fildes(2), "open failed: %r\n");
```

:::danger[Compile to the right target]
Use the native `limbo` compiler on the host, never the hosted `dis/limbo.dis`,
and never invoke `limbo -o` by hand. The module's `PATH` constant decides where
the runtime loads from, and a `.dis` compiled to any other path is **silently
ignored** — your edits appear to do nothing.

`tools/compile-limbo.sh <file.b>` reads the constant and emits to the right
place; `mk install` in the source directory does the same.

When a `.m` interface changes, every `.dis` built against the old one is stale
and fails at load time with `link typecheck` errors. Rebuild the dependents;
the post-merge git hook does this after pulls.
:::

## The shell is rc, not POSIX

Inferno's `sh` is rc-style. `&&`, `||`, and POSIX loops are not available and
are flagged in review. The full notes are in
[LIMBO-FOR-GO-PROGRAMMERS.md](https://github.com/infernode-os/infernode/blob/master/docs/LIMBO-FOR-GO-PROGRAMMERS.md#the-shell).

---

With that, [writing a 9P service](/docs/build/9p-service/) should read like
ordinary code.
