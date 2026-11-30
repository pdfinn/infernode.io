---
title: 4. Everything is a file
description: The single idea InferNode is built on, in a handful of commands.
sidebar:
  order: 4
---

This is the step that makes everything else predictable. It takes about five
minutes and there is only one idea in it.

Open a shell. In Lucia, ask the agent for one; if you are running headless, use
the terminal you already have. You want the `;` prompt.

## Read the system

Programs in InferNode do not call APIs to find out about the machine. They read
files.

```sh
; cat /dev/time
```

```sh
; cat /dev/user
```

```sh
; ls /prog
```

`/dev/time` is the clock. `/dev/user` is who you are. `/prog` is the process
table: one directory per running process, each holding files that describe it.
You don't need a system call to ask the time or to list processes: you read a
file.

Even the kernel version is a file:

```sh
; cat /dev/sysctl
Fourth Edition (20120928)
```

## Write to the system

If reading state is reading a file, then changing state is writing one.

```sh
; echo 'What is 2+2?' > /mnt/llm/ask
; cat /mnt/llm/ask
```

You just used a language model with `echo` and `cat`, without an SDK, a client
library, or any JSON. The model is mounted into your filesystem, and you talk to
it the way you talk to everything else.

:::note[9P]
The protocol underneath is **9P** (called Styx in Inferno), a small file
protocol with thirteen message types, documented in section 5 of the manual.
Anything that speaks it can appear in your filesystem: a device, a remote
machine, a language model, another agent. That is why "everything is a file"
reaches so far.
:::

## See what the agent can see

The agent's tools are files too:

```sh
; cat /tool/tools
```

That is the list of everything Veltro can do, one name per line. Each tool has
its own directory with documentation you can read:

```sh
; cat /tool/read/doc
```

Nothing is hidden behind a registry or a plugin manifest. If you want to know
what an agent is capable of, you read a file. If you want to change it, you
change what is mounted.

## Why this matters

Three consequences follow from this idea, and they are why InferNode exists:

**Everything is inspectable.** Almost all of the system's state can be read with
`cat`, so debugging an agent means reading files, not attaching a debugger to a
framework.

**Everything is scriptable.** Shell pipelines work on system internals, model
output, and agent tools alike, because they are all text in files.

**Everything is containable.** This is the important one. If every capability is
a file, then removing a capability means the file is not there, rather than
relying on a permission check that some code has to remember to perform. Step 6
shows this in practice.

## Verify

You have this step when you can answer, without looking it up: *how would I find
out what tools this agent has?*

<div class="expected">

```sh
; cat /tool/tools
```

If that was your answer, you have the idea the rest of the system is built on.

</div>

---

Next: [Give Veltro a task](/docs/quick-start/give-veltro-a-task/), with your own
instruction rather than the tour's.
