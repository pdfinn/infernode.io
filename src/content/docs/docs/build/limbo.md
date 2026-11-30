---
title: Limbo
description: The language InferNode is written in. Why it exists, what it is good at, and how to start.
sidebar:
  order: 3
---

Limbo is the language InferNode's programs are written in: the shell, the
window system, Veltro, and the services you will write yourself. Few people
have used it, so this page starts from nothing. It covers why Limbo exists,
what it lets you do that most languages don't, and enough of the language to
read the [9P service tutorial](/docs/build/9p-service/).

## Why a new language

Limbo was designed at Bell Labs in the mid-1990s by the team that built the
Inferno operating system. Dennis Ritchie, who created C and co-created Unix,
wrote its reference manual,
[The Limbo Programming Language](https://inferno-os.org/inferno/papers/limbo.html).
The manual states the purpose in one line: Limbo "is intended for applications
running distributed systems on small computers."

That goal rules out the obvious choices. C is small and fast, but on a device
without hardware memory protection one bad pointer can corrupt everything else
running on it, and a C program has to be rebuilt for every processor it runs
on. Limbo was built to fix both while staying small. In Ritchie's
words, it is "designed for safe execution even on small machines without
hardware memory protection." Everything below follows from those two
constraints: small devices, and many of them talking to each other.

## What it lets you do

### Update a running system without taking it down

A Limbo program is made of modules, and it loads them while it runs, by path,
with `load`. Each `load` checks the module's interface against what the
program expects, and gives back a fresh instance. Instances already in use
carry on with the code they were loaded with.

That makes a useful pattern possible. A long-running service can load the code
that handles each new connection at the moment the connection arrives. Install
a fixed version of that code and the next connection uses it, while
connections already open keep running undisturbed. A sketch:

```limbo
(ok, c) := sys->announce("tcp!*!9999");
for(;;){
    (n, conn) := sys->listen(c);            # wait for the next connection
    if(n < 0)
        break;
    h := load Handler Handler->PATH;        # whatever version is installed now
    if(h != nil)
        spawn h->serve(conn);
}
```

Written this way, a VPN endpoint can take a security patch, or a gateway can
learn a new protocol, without a restart and without dropping the sessions it
is carrying. Across a network of small devices, that means fewer machines
going offline for updates, and fewer gaps in what the network can do while
they come back.

### Ship one build to every machine

Limbo compiles to Dis, a portable bytecode, not to a native binary. The same
`.dis` file runs on macOS, Linux, Windows, Android and iOS, and on a Raspberry
Pi or a RISC-V board with no other operating system underneath. When a module
loads on x86-64, ARM64 or RISC-V, it is compiled to native code on the spot.

You test one build, and every device runs the build you tested. Because
modules load by path, a device doesn't even need its own copy. Here a Pi runs
the program a laptop just built, read over the network as it loads:

```sh
# on the laptop: share its compiled programs
listen 'tcp!*!styx' {export /dis} &

# on the Pi: run the laptop's build
mount 'tcp!laptop!styx' /n/laptop
bind /n/laptop/hello.dis /dis/hello.dis
hello
```

Rebuild on the laptop, and the Pi runs the new version the next time `hello`
starts. Nothing is copied, reflashed or reinstalled.

### Choose the implementation without touching the program

Because loading a module means opening a file, the version a program gets
depends on what is bound at that path in its
[namespace](/docs/concepts/namespaces/). Bind a test double there and the
program is under test. Bind a module served from another machine and the work
happens there. Bind nothing and the program can't load it at all, so access to
a module is a capability like any other file, granted or withheld per process.

### Run safely on hardware with no memory protection

Limbo has no pointer arithmetic. Arrays carry their length and every index is
checked, types are checked when the program is compiled and again when a module
loads, and code can only reach memory through references it was given.

```limbo
a := array[4] of byte;
a[10] = byte 1;      # raises an exception; nothing outside a is touched
```

A bug stops the thread that hit it instead of corrupting a neighbour. That is
what lets InferNode run many programs, and code loaded from other machines, on
small boards side by side.

### Free memory when you stop using it

Memory is reference-counted, so an object is freed the moment its last
reference goes. That includes things the outside world can see: drop the last
reference to an open file and it is closed there and then, not at some later
collection.

```limbo
fd := sys->open("/dev/sysname", Sys->OREAD);
# ... use fd ...
fd = nil;            # the file is closed here
```

A collector still runs to clean up cyclic structures, but it works in small
steps between time slices. There are no long pauses, which suits sensors,
audio and control loops that need to answer on time.

### Write concurrent code with channels, not locks

`spawn` starts a thread, and threads talk over typed channels. `alt` waits on
several channels at once and takes whichever is ready. The language has no
locks; threads coordinate by passing messages, which rules out a whole class of
locking bugs. The style comes from Tony Hoare's CSP, by way of Rob Pike's Newsqueak
and Phil Winterbottom's Alef. Go later took up the same ideas.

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

### Describe data precisely

Strings are Unicode. Lists and tuples are built in. A `pick` ADT is a tagged
union: a value that is one of a fixed set of shapes, and code that takes it
apart by shape.

```limbo
Reading: adt {
    pick {
    Temp =>  celsius: real;
    Door =>  open: int;
    Fault => why: string;
    }
};

describe(r: ref Reading): string
{
    pick x := r {
    Temp =>  return sys->sprint("%.1f C", x.celsius);
    Door =>  if(x.open) return "door open"; return "door shut";
    Fault => return "fault: " + x.why;
    }
    return nil;
}
```

Functions return tuples, which is how errors come back alongside results, and
lists come with `hd`, `tl` and `::`:

```limbo
(ok, d) := sys->stat("/dev/sysname");
hosts := "pi" :: "jetson" :: "laptop" :: nil;
for(l := hosts; l != nil; l = tl l)
    sys->print("%s\n", hd l);
```

## A first program

Every program is a module: a `.m` file declares its interface, a `.b` file
implements it. A program that uses another module includes that module's
interface and loads it at run time:

```limbo
include "sys.m";
    sys: Sys;

init(nil: ref Draw->Context, args: list of string)
{
    sys = load Sys Sys->PATH;
    sys->print("hello\n");
}
```

`load` returns `nil` if the file is missing or its interface doesn't match, so
check it in real code.

:::danger[Compile to the right target]
Use the native `limbo` compiler on the host, never the hosted `dis/limbo.dis`,
and never invoke `limbo -o` by hand. The module's `PATH` constant decides where
the runtime loads from, and a `.dis` compiled to any other path is **silently
ignored**, and your edits appear to do nothing.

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

## If you know Go

Go came later, from some of the same Bell Labs people (Rob Pike worked on
both), and shares Limbo's channel-based concurrency. If you write Go, most of
Limbo will feel familiar. Here is how the pieces line up:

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

And five habits from Go that will trip you up:

**There are no unsigned integers except `byte`.** `int` and `big` are signed,
and `>>` on them always copies the sign bit, so there is no Go-style `uint`
shift that fills with zeros. Mask after shifting when you want the bits as
unsigned: `(x >> 24) & 16rFF`. Going the other way, a `byte` is always
0 to 255, so sign-extend it yourself, converting first because Limbo never
converts implicitly: `v := int b; if(v >= 128) v -= 256;`.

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

---

With that, [writing a 9P service](/docs/build/9p-service/) should read like
ordinary code.
