---
title: Namespaces
description: Per-process, built rather than given — and the security model falls out of it.
sidebar:
  order: 2
---

Namespaces are the central idea in InferNode. Everything it claims about
security follows from them, rather than from a system layered on top.

## Per-process, built, not given

A namespace is a process's private view of the filesystem. It is not a global
tree with permissions applied on top: each process gets its own, assembled by
mounting exactly what it should have.

Two processes on the same machine can disagree completely about what `/`
contains, and neither is wrong.

## Authority is the namespace

There is no separate permission system to consult. What a process can do is
exactly what it can name. Grant a capability by mounting it; revoke one by not
mounting it. There is no third state such as "granted but disabled", and no flag
that code has to remember to check.

The construction is `nsconstruct->restrictns()`, which uses `FORKNS` to give the
process a private namespace and `NODEVS` to stop it attaching new devices to get
around the first part.

## Denial is absence

An agent confined to `/appl/veltro` that tries to read `/appl/cmd/date.b` does
not get *permission denied*. It gets **file does not exist**, because in its
world the file does not exist.

This is called the **truthful environment**. Because denial and nonexistence are
the same observation, a confined process cannot map the shape of what it is
being denied. It cannot walk a tree learning which paths exist but are
forbidden, because that category does not exist.

:::tip[The rule that follows]
If you find yourself writing a check that produces an "access denied" error for
a path a confined process can name, stop. The right fix is almost always to make
the path unnameable instead.
:::

## Attenuation composes downward

Namespace restriction is an allowlist: a shadow directory is built containing
only the permitted entries and bound over the original (`restrictdir()` in
`appl/veltro/nsconstruct.b`).

Because a child forks an already-restricted namespace and can only narrow it
further, **grants shrink monotonically down the process tree**. A subagent can
be handed exactly one MCP server, or exactly one tool, and cannot reach anything
its parent did not have.

To reason about what a delegation chain can do, you read its namespace. No
policy engine is involved.

The same mechanism shapes what the agent knows about itself. Each turn, the
running agent's actual namespace is injected into its context, and
`cat /tool/tools` shows the restricted view rather than the full catalogue.
**The enforcement mechanism and the agent's self-knowledge are the same
object.** An ungranted tool is not marked unavailable; it is simply not there.

## Distribution is namespace composition

Location transparency is not a feature anyone built here; it falls out of the
model.

`speech9p` only ever touches its local namespace. To move audio between
machines, you compose namespaces before the server starts: export `/dev` on one
host, then mount it and bind over `/dev/audio` on the other. `speech9p` itself
does not change.

Likewise `/mnt/llm` is the canonical name whether a local `llmsrv` self-mounts
there or a remote one arrives over the network:

```sh
; mount -k <keyfile> tcp!peer!5640 /mnt/llm
```

Whether the service is local or remote only changes how the name got
populated. A consumer that probes for where a service "really" is has
misunderstood the system.

## This is model-checked, not asserted

The isolation property is that a mount performed in one process group never
appears in another's mount table except by its own action. It is stated as a
TLA+ invariant over a specification of the namespace design, and checked
exhaustively in every reachable state of that specification, with zero
violations.
SPIN models cover the kernel's locking and found three real races, since fixed.
CBMC bounded-model-checks the kernel's copy code, `pgrpcpy()`, at its production
configuration, with a mutation-tested harness.

The specifications are in
[`formal-verification/`](https://github.com/infernode-os/infernode/tree/master/formal-verification).

:::caution[What that does and does not mean]
These are checks of a specification and of one function's deep copy, not a
proof that the whole implementation isolates. The TLA+ and SPIN models cannot
express shared mount structure, so the CBMC harness is the artefact that looks
at pointers, and it covers one mount shape. The exact statement of what is and
is not established is in `formal-verification/README.md`. Claims in this project
cite evidence (a `path:line`, a test, a model), and known gaps are written down
rather than rounded up to "secure."
:::

---

Next: [Contain and restore](/docs/concepts/contain-and-restore/): what this
buys you when an agent goes wrong.
