---
title: Demos
description: Short demonstrations you can run yourself, each built from the name space alone, with a script for recording it.
sidebar:
  order: 1
---

Each demo here does something unusual by arranging a name space, not by
writing a program. Each one has:

- the commands, which you can type into a shell inside InferNode;
- a control, the same thing done without the name space change, so you
  can see what the change prevents;
- the tests in the InferNode tree that run it, so the claim is checked
  and not only shown;
- a recording script: what to show and what to say, shot by shot.

They are also worked examples. To learn how to get an effect from a
name space, and what can go wrong, read the commands and then the
"what the tests found" section.

| Demo | What it shows |
|---|---|
| [Browser isolation by name space](/docs/demos/browser-isolation/) | Charon isolated from the network, or allowed one site, by composing its name space. No change to the browser. |

The [containment video](/#demo) on the home page shows the same idea for an
AI agent: a grant that is mounted, and everything else absent.

More of these decisions, written for people and agents designing with
InferNode, are in
[COMPOSITION-CASES.md](https://github.com/infernode-os/infernode/blob/master/docs/COMPOSITION-CASES.md).
