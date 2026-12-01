---
title: Editors and tools
description: Write Limbo in the editor you already use, run it in a live InferNode, and debug it there or on a board across the network.
sidebar:
  order: 4
---

You don't have to change editors to work on InferNode. Limbo, the Inferno
shell and `mk` have support in VS Code, Vim and Neovim, Sublime Text,
Visual Studio, Notepad++ and the JetBrains IDEs. Every one of them uses the
InferNode tree's own native compiler, so the errors you see are the ones the
build would give.

The editor is only half of it. Your editor stays on the host, but your
program runs in a live InferNode: an `emu` the editor starts and keeps, or a
board on the other side of the room. You build, run and debug against that
system without leaving the editor.

If you would rather work inside InferNode itself, there is
[Xenith](/xenith/), the native environment, covered
[at the end](#xenith-the-native-environment).

## Pick your editor

| Editor | What you get | Get it |
|---|---|---|
| **VS Code** (VSCodium, Cursor and other builds) | Errors as you type, Build and Install, Run in a live `emu`, a full debugger, debugging on a board | [Marketplace](https://marketplace.visualstudio.com/items?itemName=InferNode.limbo) · [Open VSX](https://open-vsx.org/extension/InferNode/limbo) · [source](https://github.com/infernode-os/vscode-limbo) |
| **Vim and Neovim** | Highlighting, indenting, `gf` on `include`, `:make` with the compiler's errors in the quickfix list | [vim-limbo](https://github.com/infernode-os/vim-limbo) |
| **Sublime Text** | Highlighting, Goto Symbol, Tools > Build with errors on their lines | [sublime-limbo](https://github.com/infernode-os/sublime-limbo) |
| **Visual Studio** 2022 and 2026 | Highlighting, comment toggling, bracket matching, indenting | [visualstudio-limbo](https://github.com/infernode-os/visualstudio-limbo) |
| **Notepad++** | Highlighting, folding, every function in the Function List | [notepadpp-limbo](https://github.com/infernode-os/notepadpp-limbo) |
| **JetBrains IDEs** | Highlighting, from the VS Code extension's grammars | [vscode-limbo](https://github.com/infernode-os/vscode-limbo#in-jetbrains-ides) |

Each one covers all three languages a tree is written in: Limbo (`.b`
sources, and `.m` interfaces), Inferno shell scripts (`#!/dis/sh`), and
mkfiles. The grammars follow the native compiler's lexer, and every
repository is tested each night against InferNode's master branch, so they
stay current as the language changes.

:::note[Where to install from]
The VS Code extension is on the
[Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=InferNode.limbo)
and on [Open VSX](https://open-vsx.org/extension/InferNode/limbo), which VSCodium and Cursor use: search for
**Limbo** in the Extensions view. The other editors install from their
repositories, as each README describes.
:::

## What every editor needs

Every editor needs a source checkout of InferNode with its native tools
built. A release is not enough, because checking code needs the compiler.
The first build takes about a minute:

```sh
./makemk.sh
export ROOT=$PWD
export PATH=$PWD/$(uname -s | sed s/Darwin/MacOSX/)/$(uname -m | sed 's/x86_64/amd64/;s/aarch64/arm64/')/bin:$PATH
for d in lib9 libbio libmath libmp libsec limbo; do (cd $d && mk install); done
```

To run and debug programs as well, build the emulator and runtime with
your platform's build script, then `mk install` in `appl`.
[QUICKSTART.md](https://github.com/infernode-os/infernode/blob/master/QUICKSTART.md)
has the full build for each platform.

The editors find the tree on their own: the nearest directory above the
file you are editing that holds `module/sys.m`, or `$ROOT`. They use the
compiler the tree built for your machine, such as `MacOSX/arm64/bin/limbo`
or `Linux/amd64/bin/limbo`.

## VS Code: a live InferNode in your editor

The VS Code extension is the most complete. It treats InferNode as a system
you work in, not a compiler you call.

**Errors as you type.** The tree's own `limbo` checks the buffer before you
save. Each error lands on the token it is about, and an error in an included
file shows both in that file and at the `include` line. Checking never
writes a `.dis` where the runtime would load it.

**Build the way the tree builds.** Build and Install runs `mk install` in the
file's directory with the tree's native tools, so each module goes to the
path the runtime loads it from. You can't compile to a path nothing reads.

**Run in a live emu.** The ▶ button on a `.b` file builds it and runs it in
the tree's own `emu`, in an **Inferno** terminal inside the editor: the
`;` prompt, with your login profile, as at a real InferNode console. The
first run starts `emu` and later runs reuse it, so the system keeps its
state while the rebuilt module is loaded fresh, with no restart. Your host
files are there under `/n/local`. Shell scripts run the same way, each in a
shell of its own.

![A Limbo spirograph run from VS Code in InferNode's emu, then stopped at a breakpoint mid-drawing and continued a turn at a time](/developers/vscode-demo.gif)

### Debugging

Set a breakpoint in the gutter and press **F5**. You don't need a
`launch.json`.

The program runs in an `emu` of its own, started with `-D` (InferNode
refuses debugging otherwise) and `-c0` (the interpreter, since only
interpreted code stops at breakpoints). Your everyday `emu` is untouched.
That `emu` serves InferNode's debugger as files,
[debugfs(4)](https://github.com/infernode-os/infernode/blob/master/man/4/debugfs),
on a loopback port under a random name that only the editor is told, and
VS Code drives it over 9P.

What you get:

- Breakpoints by line, including in modules that have not loaded yet
- Step over, into and out; continue, pause and stop
- The call stack, each frame with its source line
- Locals, arguments and module globals, with adts, lists, arrays and
  channels opening like folders
- Hover and watch expressions (`p.x`, `l.tl.hd`, `a[2]`)
- Conditional breakpoints, hit counts and logpoints
- A stop at the line of any uncaught exception (a nil dereference, an
  array bounds error, a `raise`), with the stack and variables as they were
- Every spawned Prog as a thread. When one stops, they all stop, as Go's
  debugger does with goroutines

### Debugging on a board

A program that needs a camera, a GPU or a panel is best debugged where it
runs. Point a launch entry at the board's debugger, and VS Code builds the
program on your machine, puts it on the board, and debugs it there with the
same breakpoints, stack and variables:

```json
{
	"type": "limbo",
	"request": "launch",
	"name": "Debug on the Jetson",
	"program": "${file}",
	"board": "tcp!jetson!17020"
}
```

On the board, an InferNode started with `-D` runs `svc/debug`, which serves
its debugger with listen(1)'s keys. An `attach` entry debugs Progs that are
already running there, chosen by pid or by module name (`Httpd`), and
detaching leaves them running. A board on the native kernel, such as a
Raspberry Pi, allows debugging when its boot command line has the word
`progdebug`.

This is the same design as everything else in InferNode. The board's
debugger is a file tree, and your editor's `emu` mounts it with your keys:
authenticated and encrypted, as any other remote mount is. Nothing about
debugging across the network is special. The debugger is just one more
thing that can be mounted.

:::note[Build from source for now]
`svc/debug` and the `progdebug` boot option are on InferNode's master
branch and arrive in the next release. Until then, the board needs an
InferNode built from master.
:::

## Vim, Sublime Text and the rest

The other editors cover the editing: highlighting that follows the native
compiler's lexer, indenting the way the Inferno sources are written, and
building with the tree's own tools.

- **Vim and Neovim.** `:make` checks the file with the tree's `limbo`
  (`-e -w`, writing nothing) and puts its errors and warnings in the
  quickfix list. In an mkfile, `:make` runs `mk install` with the tree's
  tools on `PATH`. `gf` and `[i` on `include "sys.m"` follow it through the
  tree's `module/`. Install it as a package:
  `git clone https://github.com/infernode-os/vim-limbo ~/.vim/pack/infernode/start/vim-limbo`.
- **Sublime Text.** Tools > Build checks the file with the tree's `limbo` and
  puts its errors on their lines. A second build variant runs `mk install`.
  Goto Symbol (Ctrl+R) lists the functions, modules and adts. Until it is
  listed in Package Control, clone it into your Packages folder as `Limbo`.
- **Visual Studio.** The VS Code extension's grammars, through Visual
  Studio's own TextMate support. Until it is on the Marketplace, install the
  `limbo-vsix` artifact that the repository's CI keeps.
- **Notepad++.** User-defined languages for all three, and a Function List
  parser for Limbo, installed by hand as the README describes.
- **JetBrains IDEs.** IntelliJ, GoLand, CLion and the rest read the VS Code
  extension's grammars directly: clone `vscode-limbo` and add the folder
  under Settings > Editor > TextMate Bundles.

For running and debugging, use VS Code, or the InferNode shell beside your
editor.

## Xenith: the native environment

[Xenith](/xenith/) is InferNode's own environment, descended from Plan 9's
Acme. It is the closest thing InferNode has to a native IDE. It runs inside
InferNode, so the shell, the plumber, the debugger and every mounted service
are right there in its windows. An agent works in the same windows you do,
editing through Xenith's own files over 9P, so you watch each change as it
is made.

You can use Xenith on its own, or alongside your usual editor:

- **On host files.** `xen file.b` opens files from macOS, Linux or Windows
  in a Xenith that runs nothing but the editor. Every release ships `xen`,
  with nothing to build. With `xen -w` it waits until you close the file,
  so it can be your `EDITOR`.
- **From a host terminal.** With plan9port's plumber running,
  `plumb foo.b:42` in any terminal opens the file at that line in the
  Xenith you already have open.
- **From another machine.** A file on a machine you ssh to can be plumbed
  from there into Xenith on your desktop, and saving saves it on that
  machine. Its file system is mounted over ssh, with no listener on the
  remote host.

[docs/XEN.md](https://github.com/infernode-os/infernode/blob/master/docs/XEN.md)
covers setup, themes, and remote hosts.

## Coding with an AI agent

The tree carries guidance and skills that help coding agents understand
InferNode's conventions, apply them consistently, and explain the choices
they make.
[AGENTS.md](https://github.com/infernode-os/infernode/blob/master/AGENTS.md)
(for any agent) and
[CLAUDE.md](https://github.com/infernode-os/infernode/blob/master/CLAUDE.md)
give the design rules, the build, the traps (stale bytecode, compiling to a
path nothing loads) and the tests. Claude Code reads `CLAUDE.md` and the
skills below when you open the tree; Codex and other agents read
`AGENTS.md`.

### Project skills

The skills under
[`.claude/skills/`](https://github.com/infernode-os/infernode/tree/master/.claude/skills)
are playbooks for particular jobs. Each is plain Markdown, as useful to a
person, or to any other agent, as to Claude.

| Skill | Use it |
|---|---|
| [`compose-first`](https://github.com/infernode-os/infernode/blob/master/.claude/skills/compose-first/SKILL.md) | Before building, adding to or extending anything: sketch the name space the job needs, compose what exists, and write only the missing piece |
| [`ninep-server`](https://github.com/infernode-os/infernode/blob/master/.claude/skills/ninep-server/SKILL.md) | Writing a 9P file server or a Veltro tool: file2chan or styxservers, registration, the audit hooks |
| [`limbo-dev`](https://github.com/infernode-os/infernode/blob/master/.claude/skills/limbo-dev/SKILL.md) | Compiling Limbo: the native toolchain, the wrong-target trap, stale bytecode |
| [`limbo-test`](https://github.com/infernode-os/infernode/blob/master/.claude/skills/limbo-test/SKILL.md) | Writing and running tests at the right tier, and what CI gates |
| [`gui-test`](https://github.com/infernode-os/infernode/blob/master/.claude/skills/gui-test/SKILL.md) | Testing GUI work headlessly: driving `/mnt/ui`, Tk to PNG, screenshots with `scap` |
| [`emu-dev`](https://github.com/infernode-os/infernode/blob/master/.claude/skills/emu-dev/SKILL.md) | The emulator's C: blocking rules, device wiring, driver layering |

### Compose first

`compose-first` is the one to read even if you never use an agent. An
agent handed a task in an unfamiliar system tends to write a new program
for it. In InferNode, most of the pieces already exist as commands,
modules, file servers and other machines, so most of the job is arranging
them. Before any code, the skill has the agent write down the mounts and
binds you will have when the job is done, the machine each comes from, and
whether it exists now:

```
mount -k key 'tcp!pi!5640' /mnt/video       # the Pi's camera     have
mount -k key 'tcp!jetson!5641' /mnt/vision  # the Jetson's GPU    have
bind -a /mnt/vision/1/layer /mnt/video/0/layer   # boxes over it  have
; mpeg/vidplay9p /mnt/video/0
```

If every line exists, the job is a composition: run it and show it. A line
nobody serves is the missing piece, and the only thing to consider
writing. If the sketch has only one machine in it, the agent asks you
what other machines there are, and proposes where part of the job would
sit better (a GPU, an always-on watch, the disks the data is on). What
every program would want, such as another machine, a key, sorting or
saving, goes in the name space or the pipeline, not in a new flag.

It comes with the material it draws on:

- [Design principles](https://github.com/infernode-os/infernode/blob/master/docs/DESIGN-PRINCIPLES.md): the reasoning, with
  wrong and right examples from this tree
- [Composition cases](https://github.com/infernode-os/infernode/blob/master/docs/COMPOSITION-CASES.md): decisions as they
  were made, with what was weighed, to read before making the next one
- [Pieces by job](https://github.com/infernode-os/infernode/blob/master/docs/PIECES.md), and `tools/whatis | grep -i word`
  to search the manual
- [Unix habits that do not carry over](https://github.com/infernode-os/infernode/blob/master/docs/UNIX-HABITS.md): the
  commands have Unix names and are not the Unix commands
- [The principles evaluation](https://github.com/infernode-os/infernode/tree/master/tools/principles-eval):
  the tasks the guidance is tested with, given to fresh coding agents,
  with what a pass and a failure look like

## Reference

- [Limbo](/docs/build/limbo/): the language, and why it exists
- [Limbo for Go programmers](https://github.com/infernode-os/infernode/blob/master/docs/LIMBO-FOR-GO-PROGRAMMERS.md)
- [The Inferno shell](https://github.com/infernode-os/infernode/blob/master/docs/INFERNO-SHELL.md):
  the rc-style dialect, and how it differs from POSIX sh
- [Writing a 9P service](/docs/build/9p-service/)
