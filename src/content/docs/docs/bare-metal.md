---
title: Run on bare metal
description: InferNode as the operating system itself, with nothing underneath — on ARM64 and RISC-V, or under QEMU.
---

InferNode usually runs *hosted*: `emu` is a program on macOS, Linux or
Windows, and the host's kernel does the scheduling, the memory and the
devices. It can also run **native**, as the operating system itself, with
nothing underneath. The kernel boots, brings up the hardware, starts the Dis
virtual machine, and runs the same Limbo bytecode the hosted emulator runs:
the same shell, the same Tk, the same desktop and Lucia.

This page is the short version. The full manual is
[docs/BAREMETAL.md](https://github.com/infernode-os/infernode/blob/master/docs/BAREMETAL.md)
in the InferNode repository.

## Where it runs today

| Board | State |
|-------|-------|
| **Raspberry Pi 3B+** (`os/bcm2837`) | Runs on the real board, and on QEMU's `raspi3b`. Ethernet, Wi-Fi, Bluetooth, SD card, HDMI/DSI, USB keyboard and mouse, touch, GPIO, audio, A/B kernel update, boot watchdog. |
| **Raspberry Pi Zero 2 W** (`os/bcm2837`) | Runs on the real board, with the 3B+'s kernel, boot firmware and `config.txt` as they are. Wi-Fi, Bluetooth, the desktop on mini HDMI, USB on the OTG port, the camera at 30 frames a second, I2C, SD card, A/B kernel update. |
| **Raspberry Pi 4B** (`os/bcm2711`) | Runs on the real board: SD card, gigabit Ethernet, both radios, USB-A, the 7" panel and all four cores. Boots to the desktop under QEMU's `raspi4b`. |
| **Raspberry Pi 5** (`os/bcm2712`) | Runs on the real board (8GB, rev 1.0); no emulator models a Pi 5. All four cores, gigabit Ethernet, USB, Wi-Fi, Bluetooth, GPIO, I2C, SPI, PWM, the real-time clock, the fan, an NVMe drive, and the desktop on either HDMI port. Not yet: two screens at once, DSI and CSI. The D0 stepping (2GB boards and later) has not been run. |
| **QEMU `virt`** (`os/virt`) | GICv2 and virtio (net, blk, keyboard, tablet, ramfb) — the kernel anywhere QEMU runs, which is what CI boots. |
| **QEMU RISC-V `virt`** (`os/riscvvirt`) | RV64GC under OpenSBI with the RISC-V Dis JIT. |
| **PolarFire SoC: BeagleV-Fire, Icicle Kit** (`os/mpfs`) | Boots under QEMU's `microchip-icicle-kit`. It has never run on a board. |

The current state of each board is kept in the
[InferNode README](https://github.com/infernode-os/infernode#bare-metal--infernode-as-the-kernel).

## How it is put together

```
appl/ → dis/            Limbo programs: sh, Tk apps, Lucia, Veltro…     (identical to hosted)
───────────────────────────────────────────────────────────────────────
os/init/                the first Limbo: osinit, USB class drivers
lib*/                   Dis VM + ARM64 and RISC-V JITs, Tk, draw, crypto, math
os/port  os/ip          the portable kernel and TCP/IP, from upstream Inferno
os/arm64                boot, traps, SMP, kmain — any AArch64 board
os/riscv64              the same for any RV64GC board
os/bcm                  what the Raspberry Pi SoCs share
os/bcm2837 │ os/bcm2711 │ os/bcm2712 │ os/virt          (ARM64)
os/riscvvirt │ os/mpfs                                  (RISC-V)
                        one board each: addresses, interrupt numbers, RNG, device list
```

The kernel image has a small **recovery root** compiled into it: `osinit`,
the shell and its builtins, file utilities, `dossrv`, and the USB and Ethernet
drivers. That is enough to reach the card, and to give you a usable console if
the card is bad. Everything else, including the whole desktop, comes off
the card (or a file server) at boot.

## Headless, or with a desktop

The machine decides at boot by one question: **is there a screen?**

**Headless**: no HDMI or DSI panel on a Pi; no `-device ramfb` under QEMU.
The machine boots to a shell on the serial console with the full namespace.
It brings up Ethernet by DHCP, mounts the card and takes its userspace from
it, so every command in `dis/` is there. You administer a headless machine
over the serial line, the network console, or whatever it is told to serve.
It is an Inferno system, so it offers and takes services with `listen`,
`styxlisten` and `mount`.

**With a desktop**: a screen is present, so the same boot goes on to
`wm/logon`, which offers Assistant (Lucia) or the Desktop, or straight past it
with `skiplogon`.
The serial console is *still* a shell with the full namespace.

With **no card at all** either kind still boots, to the recovery root
compiled into the kernel: a shell, the file utilities, the network.

## Build the kernel

There is one supported way to build the kernel, and it is the test harness.
From a built InferNode source tree:

```sh
export ROOT=$PWD
export PATH=$ROOT/<SYSHOST>/<OBJTYPE>/bin:$PATH      # the native mk and limbo
for d in appl appl/mpeg appl/veltro tests; do (cd $d && mk install); done

BAREMETAL_BUILD_DIR=/tmp/bm ./tests/host/baremetal_test.sh
```

It needs `clang`, `ld.lld`, `llvm-objcopy`, `llvm-ar`, `python3`, the native
`limbo`, a built `dis/` and `qemu-system-aarch64`. **If clang, lld or QEMU is
missing the harness skips and exits 0**: a run that says nothing about the
kernel means the toolchain was not found, not that everything passed.

Set `BAREMETAL_PLATFORMS=virt` to build only the QEMU machine, which is the
quickest. The kernels land in the build directory as `virt-kernel.img`,
`bcm2837-kernel.img` and so on.

## Try it under QEMU

Make a card image, then boot it:

```sh
printf 'local\n' > /tmp/rootpath;  : > /tmp/skiplogon
tools/mkcard.py card.img 256 /dis=dis /lib=lib /fonts=fonts /icons=icons /usr= \
    /rootpath=/tmp/rootpath /skiplogon=/tmp/skiplogon

qemu-system-aarch64 -M virt -cpu cortex-a53 -smp 4 -m 1024 \
    -kernel /tmp/bm/virt-kernel.img -serial stdio \
    -device virtio-rng-device \
    -netdev user,id=n0 -device virtio-net-device,netdev=n0 \
    -drive file=card.img,if=none,format=raw,id=sd -device virtio-blk-device,drive=sd \
    -device ramfb -device virtio-keyboard-device -device virtio-tablet-device
```

A window opens in under a minute, and the terminal you
started QEMU from is the serial console, which is a root shell throughout.
Leave `skiplogon` out for the login screen.

**Headless**: use `-nographic` in place of `-serial stdio` and drop the last
line (`Ctrl-A x` quits).

Two flags catch everyone: **`-cpu cortex-a53`** (without it `-M virt` is a
32-bit CPU and prints nothing at all) and **`-kernel …img`, not `.elf`**
(QEMU passes the device tree only to a flat image).

## Put it on a Raspberry Pi

The card is FAT32, with the partition at sector 2048 (what every imaging
tool makes). On it:

- **From Broadcom:** `bootcode.bin`, `start.elf`, `fixup.dat`.
- **`config.txt`:**

  ```
  arm_64bit=1
  enable_uart=1
  init_uart_clock=48000000
  kernel=infernode8.img
  cmdline=cmdline.txt

  [tryboot]
  kernel=tryboot.img
  cmdline=tryboot.cmd
  ```

  `tryboot.cmd` holds the single word `tryboot`.
- **The kernel** for your board, on the card as **`infernode8.img`**.
- **Userspace**, from a built tree: `dis/`, `lib/`, `fonts/`, `icons/`, and an
  empty `usr/`.
- **Radio firmware**, if you want Wi-Fi: `tools/pi-firmware.sh` fetches and
  checks it.

You need a **3.3 V USB-serial cable on GPIO 14/15** (115200 8N1). The console
is mirrored to HDMI once the framebuffer is up, but everything before that,
and every panic, is on the serial line only.

Each board has its own files and differences. The Pi 4B uses `start4.elf`,
`fixup4.dat` and its own kernel image. The Zero 2 W takes the 3B+'s files as
they are, plus the radio firmware for its own CYW43436 on its card image; it
joins the network over Wi-Fi or a USB adapter on its OTG port. The Pi 5 keeps
its firmware in EEPROM, so its card holds `kernel_2712.img`, `config.txt` and
the `bcm2712-rpi-5-b.dtb` and `bcm2712d0-rpi-5-b.dtb` device trees instead.
Its serial console is on RP1's UART.

The
[full manual](https://github.com/infernode-os/infernode/blob/master/docs/BAREMETAL.md)
lists each board's files, along with how to update the kernel without pulling
the card, the control files on the card, and how to debug a boot.
