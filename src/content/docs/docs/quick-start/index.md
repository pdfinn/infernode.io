---
title: Quick start
description: Seven steps from download to a contained agent doing work. About half an hour.
---

Work through the seven steps in order. Steps 1–4 get you a working system and
the one idea everything else rests on. If you only have twenty minutes, stop
there: you will have seen what InferNode is. Steps 5–7 are where InferNode
stops resembling anything else you have run, and where you find out whether
you want it.

Everything runs on your own machine. There is no InferNode account and nothing
to sign up for.

## The steps

| | Step | You end with |
|---|---|---|
| 1 | [Install and launch](/docs/quick-start/install/) | InferNode running on your machine |
| 2 | [Connect a model](/docs/quick-start/connect-a-model/) | Veltro able to answer you |
| 3 | [Run the tour](/docs/quick-start/run-the-tour/) | An agent demonstrating the system, using the system |
| 4 | [Everything is a file](/docs/quick-start/everything-is-a-file/) | The idea that makes the rest obvious |
| 5 | [Give Veltro a task](/docs/quick-start/give-veltro-a-task/) | Your own instruction, carried out |
| 6 | [Namespaces contain](/docs/quick-start/namespaces-contain/) | An agent failing to escape, and you knowing why |
| 7 | [Your work survives](/docs/quick-start/your-work-survives/) | Knowing what is durable and how to get yesterday back |

:::caution[Step 2 is not optional]
Veltro is an agent, so it needs a language model before it can do anything at
all. A fresh install has none configured, so it prompts you on first launch. Every
route through that prompt ends by asking you to relaunch InferNode.
Skipping it is the single most common reason the tour appears to do nothing.
:::

## What you need

- A macOS (Apple Silicon or Intel), Linux (x86_64 or ARM64), or Windows (x86_64) machine
- About 30 MB of RAM and 10 MB of disk for InferNode itself
- No toolchain or other dependencies: releases ship as prebuilt binaries, each with a published signature you can check

:::note[Running headless?]
Every step works without the GUI: on a server, in a container, or over SSH. Each
page marks the terminal path where it differs. Start at
[Install and launch](/docs/quick-start/install/) either way.
:::

## A note on what you are installing

InferNode is an operating system, not a library. It runs as an ordinary process
on your host (this is called hosted Inferno), with its own filesystem namespace,
process table, and shell. An agent inside it can reach only the paths it was
granted, and step 6 is where you test that for yourself.
