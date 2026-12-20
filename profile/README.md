<!--
SPDX-FileCopyrightText: 2026 The bootlatch contributors

SPDX-License-Identifier: MIT
-->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo-dark.svg">
  <img src="logo-light.svg" alt="bootlatch" height="56">
</picture>

bootlatch unlocks encrypted Linux machines without anyone typing the disk password at the
console. When a server with an encrypted disk starts, it asks your phone, and you approve with
your fingerprint. A laptop or a passkey in the browser works too. Phone and server talk directly
and end to end encrypted; if they cannot reach each other, a public relay passes the data on
without being able to read it. You open no port and create no account.

It works with LUKS (Debian, Ubuntu, Fedora, Arch Linux, NixOS) and with encrypted ZFS, including
the guest storage of a Proxmox VE host.

<p>
  <img src="pair-and-unlock.gif" height="560" alt="Terminal: bootlatch-server pair, then the boot waiting for the phone">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="request-dark.png">
    <img src="request-light.png" height="560" alt="The app: unlock homelab?">
  </picture>
</p>

## The parts

- **bootlatch**: the server that runs on the encrypted machine (in the initrd, or as a service
  for a ZFS dataset), and the command line client that approves from a laptop.
- **The Android app**: it shows which machine is asking, and answers after your fingerprint,
  with a key that stays in the phone's secure hardware.
- **The passkey page** at [unlock.bootlat.ch](https://unlock.bootlat.ch): unlocking from a
  browser, without the app.

MIT licensed.
