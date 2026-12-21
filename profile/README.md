<!--
SPDX-FileCopyrightText: 2026 The bootlatch contributors

SPDX-License-Identifier: MIT
-->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo-dark.svg">
  <img src="logo-light.svg" alt="bootlatch" height="56">
</picture>

**Unlock your encrypted server from anywhere.**

A server with an encrypted disk needs its password every time it starts. If nobody is there to type
it, the disk stays locked. With bootlatch, the server waits for your approval instead. You see which
server is asking and approve from wherever you are: in the Android app, in a browser with a passkey,
or on a laptop. The server then opens its disk itself.

An unlock never sends your disk password. Your device answers a one-time challenge, and the server
uses the answer to open the disk. The two connect directly, encrypted end to end. If that is not
possible, a public relay forwards the data without being able to read it, so you usually do not
have to open a port on your router. You do not need an account.

bootlatch works with LUKS on Debian, Ubuntu, Fedora, Arch Linux and NixOS, and with encrypted ZFS,
including the guest storage of a Proxmox VE host.

<p>
  <img src="pair-and-unlock.gif" height="560" alt="Terminal: bootlatch-server pair, then the boot waiting for the phone">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="request-dark.png">
    <img src="request-light.png" height="560" alt="The app: unlock homelab?">
  </picture>
</p>

## The parts

- **bootlatch** is the program that you install on your encrypted server. The same package has a
  command line client, so you can approve from a laptop.
- **The Android app** shows which server is asking. You approve with your fingerprint or PIN, and
  the key for that stays in the phone's secure hardware.
- **The unlock page** at [unlock.bootlat.ch](https://unlock.bootlat.ch) is for approving in a
  browser with a passkey or a security key, without the app.

MIT licensed.
