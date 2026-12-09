---
title: Browser isolation by name space
description: Isolate a browser, or let it reach only what you choose, by composing its name space. No change to the browser. A demo you can run, and a script for recording it.
sidebar:
  order: 2
---

A web page asks for things: style sheets, images, frames, scripts that
fetch and send beacons, a refresh, the next link. A browser that must not
leak usually handles that with an offline mode, which is a list of
requests it has to remember to refuse. Every new way of asking is a new
hole in that list.

InferNode doesn't use a list here. A program can reach only what its
name space holds, so this demo takes the network out of one window's name
space and runs the ordinary browser, Charon, in that window. Charon is
not changed or told anything.

The same mechanism also filters. What the window can reach is what is
mounted in it before it closes, so you can give it nothing, or exactly
one site, or one machine's network. The browser is the same in every
case. Only the name space changes.

![Charon showing a local page in a network-isolated window. The outside style sheet, image and frame did not load, and the status bar reads "4 resources failed"](/demo/isolated-browser/charon-isolated.png)

## The isolation

From a shell window inside InferNode (`wm/wm`, then **New**):

```sh
; load std                # pctl is one of its builtins
; pctl forkns              # this window's name space is its own from here on
; unmount /net             # the IP stack, and the connection server with it
; unmount /mnt/web         # a webfs started earlier has the network
; unmount '#^' /chan       # the host clipboard is a way out too
; unmount '#^' /dev
; bind -b '#i' /dev        # the screen: granted before the door shuts
; pctl nodevs              # from now on, nothing new can be attached
; wm/charon file:///tmp/isolated.html
```

Every command is a standard one, and no code was written. The shell
itself is now isolated, so everything you start from it is too.

## Try it

**1. Something to watch.** On the host, in an empty directory, make the
outside world and start a listener that prints every request it gets:

```sh
$ mkdir outside; cd outside
$ echo 'body { color: red }' > leak.css
$ echo 'the outside world' > frame.html
$ python3 -m http.server 8000
```

**2. A page that tries to leave.** Save this as `tmp/isolated.html` under the
InferNode root. Inside InferNode that file is `/tmp/isolated.html`.

```html
<html><head><title>Cannot leave</title>
<link rel="stylesheet" href="http://127.0.0.1:8000/leak.css">
</head><body>
<h1>This page cannot leave the machine</h1>
<p><a href="http://127.0.0.1:8000/link">A link to the outside</a></p>
<p>Image: <img src="http://127.0.0.1:8000/leak.png" alt="[outside image]"></p>
<p>Frame: <iframe src="http://127.0.0.1:8000/frame.html"></iframe></p>
</body></html>
```

The screenshots on this page come from the GUI test. Its page also
shows one file of the local machine, to prove that local reads still work.

**3. The control.** In an ordinary shell window, run
`wm/charon file:///tmp/isolated.html`. The listener prints a `GET` line for
the style sheet, the image and the frame, and the text turns red. The page has left the machine.

![The same page in a Charon with the network. The outside style sheet has turned the text red and the frame shows "the outside world"](/demo/isolated-browser/charon-networked.png)

**4. Isolated.** In a new shell window, run the commands above. The page
draws and the local parts load. The listener prints nothing.

**5. Push on it.** Click the link. Charon shows its error page:

![Charon's error page: "dial tcp!127.0.0.1:28882: '/net/tcp' does not exist"](/demo/isolated-browser/charon-isolated-click.png)

Read the error. Nothing *refused* the connection. `/net/tcp` does not
exist in this window, so there was nothing to dial. Then try to get the
network back from the isolated shell:

```sh
; bind -a '#I' /net
bind: #I: mount/attach disallowed
; mount -A tcp!127.0.0.1!8000 /n/x
mount: can't dial tcp!127.0.0.1!8000: '/net/tcp' does not exist (/net/tcp/clone)
; ns
```

`ns` prints the window's whole name space. What it lists is everything
this window has. There is no `/net` and no `#I` in it.

## What the tests found

The recipe above is the result of two tests in the InferNode tree,
`tests/host/charon_isolated_test.sh` (headless, 26 checks) and
`tests/host/charon_isolated_gui_test.sh` (in a window, checked by pixel).
Each runs a listener on the host that records every connection, and
each runs a control with the network to prove that the listener would
have seen the requests. Some of what they found isn't obvious:

- **Removing `/net` alone leaks.** An inherited `/mnt/web` (the webfs
  that Charon uses to fetch) was started with the network, and it dials
  on the page's behalf. Every service that is mounted before the window is
  isolated is a way out. Read `ns` and remove what shouldn't be there.
- **The clipboard and the plumber are ways out of the same kind.** What
  a page puts in them, something outside reads.
- **Grants are made before `nodevs`, never after.** If the draw device
  isn't bound first, the window can't open.
- **An isolated program can't publish its files.** `nodevs` refuses
  `#s<name>`, so `wm/charon -h` can't post its control files to
  `#scharon`. That's correct, because `#scs` (the connection server) is
  reached through the same device. An agent that drives an isolated
  browser runs inside the same name space with it.
- **Scripts run and fail.** With Charon's scripts turned on, a page's
  `fetch`, XHR and beacon all run and all get errors. Nothing gets out.

## Filtering: grant what it may reach

Isolation is the case with no grants. Filtering is the same recipe with
grants: whatever you mount before the window is closed is what the
browser can reach, and nothing else.

**One site.** The reader may see exactly one document library. Mount it,
then close the window:

```sh
; mount -k key 'tcp!library!5640' /n/library
; pctl forkns; unmount /net; unmount /mnt/web; bind -b '#i' /dev; pctl nodevs
; wm/charon file:///n/library/index.html
```

That mount is one 9P conversation, made before the isolation and kept by it.
Inside the window you can browse the library, but a new mount fails, to the
library or to anywhere else. The test runs this with a second emulator
as the library.

**One machine's network.** Mount a gateway's `/net` over the window's own
(the composition in
[COMPOSITION-CASES.md](https://github.com/infernode-os/infernode/blob/master/docs/COMPOSITION-CASES.md),
case 1), then close the window. Every connection the browser makes leaves
from the gateway, so the gateway's own policy is the filter, and it holds
for every program in the window. `tests/host/net_import_test.sh` tests the
`/net` import itself; the browser on top of it has not been tested yet.

```sh
; mount -k key 'tcp!gateway!5650' /n/gw
; pctl forkns; bind /n/gw /net; unmount /mnt/web; bind -b '#i' /dev; pctl nodevs
; wm/charon http://intranet/
```

## What it does not do

- **It doesn't hide the machine's own files.** `/` is still the host
  tree, and a page can read and show anything in the name space. What
  it can't do is send anything anywhere. To narrow the files as well,
  build the name space from nothing with `/dis`, the fonts and the
  documents granted, the way `restrictns` builds an agent's
  ([step 6](/docs/quick-start/namespaces-contain/)).
- **It trusts what is granted.** Every mount made before the isolation is a
  door. The filtering examples authenticate and encrypt their mounts,
  and yours should too.

## Recording script

Use this to record the demo as a video of about two minutes. Show
`wm/wm` with two shell windows side by side and a host terminal running
the listener below them.

| # | On screen | Say |
|---|---|---|
| 1 | Host terminal: `python3 -m http.server 8000`, empty | "This prints every request that reaches the outside world." |
| 2 | Left shell: `wm/charon file:///tmp/isolated.html`. The page turns red and the listener scrolls | "An ordinary browser and a local page. The page has already called out three times." |
| 3 | Right shell: type the isolation lines slowly | "This window loses the network, the web service, the clipboard. It keeps the screen. Then it can't attach anything new." |
| 4 | Right shell: `wm/charon file:///tmp/isolated.html`. Black text, the listener stays still | "Same browser, same page. Nothing went out." |
| 5 | Click the link and hold on the error page | "It doesn't say *denied*. It says `/net/tcp` does not exist. Nothing was refused, because there was nothing there to refuse." |
| 6 | Right shell: `bind -a '#I' /net`, then `ns` | "And it can't get the network back. This listing is everything the window has." |
| 7 | A third shell: mount the library, close the window, browse it | "Filtering is the same recipe with one grant: this window reaches the library and nothing else." |
| 8 | All three windows side by side | "No offline mode and no firewall rule. A few lines of name space, and it works for any program." |

Finish on the `ns` listing, since the whole demo rests on it.
