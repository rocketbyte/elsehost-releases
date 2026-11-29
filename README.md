# Elsehost

> It's like localhost, just somewhere else.

Elsehost runs your Docker Compose projects on another machine (a home server,
a spare PC, or a cloud VM) while you keep editing on your own computer. Your
code syncs both ways, and the project's ports open on `localhost`.

## Download

Get the latest version from the
[releases page](https://github.com/rocketbyte/elsehost-releases/releases/latest).

| Platform | File |
| --- | --- |
| macOS (Apple silicon) | `Elsehost-<version>-arm64.dmg` |
| macOS (Intel) | `Elsehost-<version>-x64.dmg` |
| Windows | `Elsehost-Setup-<version>-x64.exe` (or `-arm64.exe`) |
| Linux | `Elsehost-<version>-x64.AppImage` (or `-arm64`), or the `.deb` package |

Elsehost updates itself: new versions download in the background and install
the next time you quit the app.

## Requirements

- A machine to run your projects on that you can reach with `ssh` using a key
  (no password prompt) and that has Docker with the Compose plugin.
- A project with a `compose.yaml` or `docker-compose.yml`.

## About this repository

This repository only hosts Elsehost's signed installers and update files. The
source code is private.

Copyright © 2026 RocketByte. All rights reserved.
