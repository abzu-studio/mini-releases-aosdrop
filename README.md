<div align="center">

# toss

**Send to and receive from iPhones, iPads and Macs, over Owly's AWDL radio.**<br>
The AirDrop of [Agent OS](https://github.com/abzu-studio/agent-os), on its own.

[![Release](https://img.shields.io/github/v/release/abzu-studio/mini-releases-toss?label=release&color=3341c9&style=flat-square)](https://github.com/abzu-studio/mini-releases-toss/releases/latest)
[![Signed](https://img.shields.io/badge/builds-signed-3341c9?style=flat-square)](https://github.com/abzu-studio/agent-os/blob/main/docs/supply-chain.md#tool-releases)
[![Rust](https://img.shields.io/badge/rust-LTO-0c1117?style=flat-square)](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/toss)
[![License: MIT](https://img.shields.io/badge/license-MIT-0c1117?style=flat-square)](LICENSE)

[Install](#install) · [Releases](https://github.com/abzu-studio/mini-releases-toss/releases) · [Agent OS](https://github.com/abzu-studio/agent-os) · [Issues](https://github.com/abzu-studio/agent-os/issues)

</div>

AirDrop for Agent OS (module `toss`): send files and links to iPhones,
iPads and Macs nearby, and receive from them, with nothing to install on the
Apple side.

![AirDrop on the companion app: receiving for 7 more minutes, an iPhone asking to send two photos, and what was sent and received](companion.png)

Apple's radio link (AWDL) and the AirDrop protocol come from
[Owly](https://github.com/t4t5/owly) (package `owly`, MIT, Rust), which runs
AWDL in userspace on ordinary Wi-Fi cards. toss is the desktop around it:
when to hold the radio, prompts, the device picker and the companion tab.

## Use it

- **Receive:** `toss on` (or the palette's *AirDrop: receive for 10
  minutes*, or the companion app's Toss tab). For 10 minutes this computer
  shows up in the share sheet of Apple devices set to **Everyone for 10
  Minutes**. Each transfer asks first: a notification with Accept and
  Decline, also answerable from the companion app. Files land in
  `~/Downloads`; links are offered to open. `toss off` stops early.
- **Send:** right-click files in Dolphin, **AirDrop**, or `toss send
  FILE...` (`--url URL...` for links). A picker (seek) lists the devices as
  they answer; pick one. The receiving iPhone or Mac must be set to Everyone.
- `toss status` prints the state as JSON.

## What to expect

- **Wi-Fi card.** It needs one Owly supports: see its
  [hardware table](https://github.com/t4t5/owly#supported-hardware) and run
  `owly doctor`. Many Intel, Realtek and MediaTek cards work.
- **Exclusive mode.** On most Intel cards, Wi-Fi is down while AirDrop holds
  the radio (10 minutes visible, or one send). Wired networking is not
  affected; on Wi-Fi alone, the connection comes back when AirDrop ends.
- **Speed.** Intel cards run AirDrop on channel 6: a 2.4 MB photo takes
  10-17 s. Shared-mode cards (MediaTek MT7925, several Realtek) are faster
  and keep Wi-Fi up.
- **Everyone only.** Contacts Only needs Apple-issued certificates no Linux
  tool has, so the Apple device must be set to Everyone.

## How it works

```
Dolphin / palette / companion ──unix socket──> toss (on demand) ──pipes──> owly CLI ──D-Bus──> owlyd (radio)
                                                  └── notifications (Accept/Decline) ── glance
```

- **On demand.** systemd holds `$XDG_RUNTIME_DIR/toss.sock`
  (`toss.socket`) and starts toss on the first command. toss runs
  `owly radio up` only while visible, browsing or sending, `owly receive`
  only while visible, and exits half a minute after the radio is given back.
  owlyd doesn't exit by itself, so toss stops it then (a polkit rule,
  `dotfiles/etc/polkit-1/rules.d/50-toss.rules`, allows exactly that).
- **Owly's CLI.** toss reads its JSON Lines events (`--json`, after
  Owly 0.5.0) and, from 0.5.0 itself, the same events from its text output.
- **One small process.** Single-threaded, blocked in `poll(2)` over the
  socket, Owly's JSON Lines pipes and the session bus. Notifications go
  straight to `org.freedesktop.Notifications` with pair's D-Bus client.
- **Firewall.** `dotfiles/etc/nftables.conf` lets Owly's receiver (TCP 8771)
  in on the AWDL link only, from link-local addresses.
- **Received history.** The last 30 received files and links are kept in
  `~/.local/state/toss/received` for the companion tab.

The socket takes one line per connection: `on SECONDS`, `off`, `toggle`,
`accept ID`, `decline ID`, `browse`, `send DEVICE<TAB>FILE...`,
`url DEVICE<TAB>URL...`, `open PATH` (a received one) or `watch`, and answers
with the state as one JSON line (`watch` keeps sending it on every change).

Dependencies: `pair` (its D-Bus client), `serde_json` and `rustix`, all
already in the workspace.

## Install

In [Agent OS](https://github.com/abzu-studio/agent-os) it is already there. On its own, on any x86-64 Linux with
a Wayland desktop: download the latest release, check its signature against
the Agent OS release key, and put it on your `PATH`.

```sh
u=https://github.com/abzu-studio/mini-releases-toss/releases/latest/download
curl -fLO $u/toss-x86_64.tar.gz -fLO $u/SHA256SUMS -fLO $u/SHA256SUMS.sig
curl -fLo release-signers https://raw.githubusercontent.com/abzu-studio/agent-os/main/.github/release-signers
ssh-keygen -Y verify -f release-signers -I release@agent-os -n file -s SHA256SUMS.sig < SHA256SUMS && sha256sum -c --ignore-missing SHA256SUMS
tar xf toss-x86_64.tar.gz && install -Dm755 -t ~/.local/bin toss/toss
```

## Source

This repository is a read-only mirror of
[`tools/crates/toss`](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/toss), updated on every change
to it. Issues, ideas and pull requests go to [Agent OS](https://github.com/abzu-studio/agent-os).
