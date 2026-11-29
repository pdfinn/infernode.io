---
title: Build a 9P service
description: Write a real InferNode service end to end — design, code, test, man page.
sidebar:
  order: 1
---

Adding a capability to InferNode means serving files. This section walks a
complete service from namespace sketch to shipped man page, using one that
already exists in the tree so you can read the finished thing alongside each
step.

The service is `countfs`: a counter with three files and three control verbs.
It is deliberately tiny: small enough to hold in your head, but complete enough
to exercise the conventions every real service starts from.

| Artifact | Path |
|---|---|
| The service | `appl/cmd/countfs.b` (~200 lines) |
| Its bytecode | `dis/countfs.dis` (built by `mk install`) |
| Contract test | `tests/inferno/countfs.sh` |
| Man page | `man/4/countfs` |

Everything it produces compiles and passes in CI.

## Before you start

You need a source checkout rather than a release, because building bytecode
needs the toolchain. See
[QUICKSTART.md](https://github.com/infernode-os/infernode/blob/master/QUICKSTART.md)
for the per-platform build.

You should also have read
**[Design the interface first](/docs/concepts/design-first/)**. This section is
the practice; that page is the theory, and the tutorial assumes it.

## The two pages here

- **[Writing a 9P service](/docs/build/9p-service/)**: the seven steps, from
  sketch to man page
- **[Limbo](/docs/build/limbo/)**: the language InferNode is written in, why
  it exists, and what it is good at

:::tip[New to Limbo? Most people are.]
InferNode services are written in Limbo, a small language from Bell Labs
designed for distributed systems on small devices. The
[Limbo page](/docs/build/limbo/) explains why it exists and what it is good
at, and ends with a section for Go programmers, who will find much of it
familiar.
:::
