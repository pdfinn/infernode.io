---
title: 1. Install and launch
description: Download a release for your platform and get InferNode on screen.
sidebar:
  order: 1
---

Releases ship as prebuilt binaries for macOS, Linux and Windows. There is no
toolchain to install and no build step: download, extract, and run.

All downloads on this page come from the
[latest release page](https://github.com/infernode-os/infernode/releases/latest).

:::caution[Match the tarball to your CPU]
`amd64` is Intel and AMD. `arm64` is Jetson, Raspberry Pi, and Apple-Silicon
Linux. Running the wrong one fails with `ld-linux-aarch64.so.1: No such file`
or a similar loader error. That message means the wrong architecture, not a
broken download.
:::

## macOS (Apple Silicon or Intel)

With Homebrew:

```sh
brew install --cask infernode-os/tap/infernode
```

Or download [`infernode-*-macos-arm64.dmg`](/download/infernode/macos-arm64.dmg) (Apple Silicon) or
[`infernode-*-macos-amd64.dmg`](/download/infernode/macos-amd64.dmg) (Intel), open it, drag InferNode to
Applications, and launch it.

## Linux (x86_64 or ARM64)

Download [`infernode-*-linux-amd64-gui.tar.gz`](/download/infernode/linux-amd64-gui.tar.gz), or
[`-arm64-`](/download/infernode/linux-arm64-gui.tar.gz) for Jetson,
Raspberry Pi, and Apple-Silicon Linux. SDL3 is bundled, so there is nothing
else to install.

```sh
tar xzf infernode-*-linux-amd64-gui.tar.gz
cd infernode-*-linux-amd64-gui
./infernode
```

Optionally, add an app-menu icon and put `infernode` on your `$PATH`:

```sh
./setup-desktop.sh
```

`./setup-desktop.sh --no-path` installs the icon only, `--no-icon` the `PATH`
wrapper only, and `--uninstall` removes both.

## Windows (x86_64)

Download [`infernode-*-windows-amd64-gui.zip`](/download/infernode/windows-amd64-gui.zip) and extract it. Then, in order:

1. Double-click **`setup-windows.bat`**
2. Double-click **`InferNode.exe`**

:::caution[Run the .bat first: this step is not optional]
Windows tags zips downloaded in a browser with the Mark of the Web, and every
extracted file inherits the tag, so SmartScreen silently blocks `InferNode.exe`.
`.bat` files are exempt from that check, so `setup-windows.bat` can still run,
and the first thing it does is clear the tag from the bundle. It also configures
an LLM backend.
:::

The Windows build is not code-signed yet. Signing through the
[SignPath Foundation](https://signpath.org/), a non-profit that signs
open-source releases with certificates issued by SSL.com, is being set up;
until it is live, `setup-windows.bat` is what gets past SmartScreen.

## Headless, container, or server

Without a GUI or a display, run the container image:

```sh
docker run -it ghcr.io/infernode-os/infernode:latest
```

The image is multi-arch (amd64 and arm64) and carries SLSA build provenance.
For a bare tarball instead, take `infernode-*-linux-amd64.tar.gz` (no `-gui`)
and run `./infernode-headless`.

You will land at the Inferno shell prompt, `;`, rather than in a window. Every
later step marks the terminal path where it differs.

## Verify

**With the GUI**, a login screen may first ask you to choose an interface.
Choose **Assistant**: that is Lucia, the voice assistant this guide uses, and
your choice is remembered. You should then see a window in three zones, with a
welcome document already loaded:

<div class="expected">

- **Conversation**: where you talk to the agent
- **Presentation**: where documents, apps, and output appear
- **Context**: tool toggles, granted paths, and what the agent knows

</div>

:::note[Assistant or Desktop]
**Assistant** is Lucia: you talk to Veltro by voice or keyboard, and agents put
documents in front of you by writing files. **Desktop** is the traditional
Plan 9-style desktop of overlapping windows and a shell. You can switch at the
next login.
:::

The welcome document is `/lib/veltro/welcome.md`, displayed in the presentation
zone on first launch.

If Veltro instead greets you with a dialogue titled **LLM Setup**, that is
expected on a fresh install. It means no model is configured yet, which is what
the next step is for.

**Headless**, you should get a prompt and a version:

```sh
; cat /dev/sysctl
Fourth Edition (20120928)
```

That is InferNode reporting its kernel version through a file. Doing everything
through files is the central idea of the system, and the subject of step 4.

## Checking the download (optional)

Every release asset is published with a cosign bundle (`.pem` and `.sig`) and a
signed `SHA256SUMS.txt`. If you verify signatures as a matter of habit, they are
on the [release page](https://github.com/infernode-os/infernode/releases/latest)
next to the binaries.

## Troubleshooting

**`ld-linux-aarch64.so.1: No such file`**: wrong architecture. Get the other
tarball.

**Windows: nothing happens when you double-click `InferNode.exe`**: you skipped
`setup-windows.bat`. SmartScreen is blocking it silently. Run the `.bat`, then
try again.

**The window opens and closes immediately**: run the binary from a terminal
instead of a file manager so you can read the error it prints.

---

Next: [Connect a model](/docs/quick-start/connect-a-model/). Veltro needs
something to think with before it can do anything.
