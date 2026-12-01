# FBNeo LAN Launcher

**English** | [简体中文](README.zh-CN.md)

> **Play FBNeo with a friend on your LAN — no server, no typing, just pick a ROM and fight.**

[![Build](https://github.com/nitsuboy/fightcade-fbneo-lan/actions/workflows/c-cpp.yml/badge.svg)](https://github.com/nitsuboy/fightcade-fbneo-lan/actions/workflows/c-cpp.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Language: C99](https://img.shields.io/badge/language-C99-00599C.svg)](#build)
[![Made with raylib](https://img.shields.io/badge/made%20with-raylib-black.svg)](https://www.raylib.com/)
[![Platform: Windows | Linux](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-lightgrey.svg)](#requirements)

A small desktop launcher for **Fightcade's FBNeo** (`fcadefbneo.exe`) that starts a **direct-connect netplay session over your local network**. Pick a ROM, find your friend automatically on the LAN, choose P1 or P2, and press **LAUNCH GAME**.

## Why this exists

Direct-connect netplay in FBNeo is powerful but has no friendly front end: you have to launch the emulator with a long command line like

```text
fcadefbneo.exe quark:direct,<rom>,<port>,<peer-ip>,<peer-port>,<side>,0 -w
```

...and get the IP, ports and side right every single time. This launcher does all of that for you:

- scans your Fightcade ROM folder and gives you a dropdown
- finds other players on the same network automatically
- fills in the ports and the `quark:direct,...` arguments
- remembers your settings between sessions
- shows the launched game's command, PID and exit code

## Features

- **Automatic LAN discovery** — broadcasts on UDP `7500` and lists peers by hostname + IP, so you don't have to hunt for addresses
- **ROM picker** — scans `*.zip` files from your Fightcade FBNeo ROM folder
- **P1 / P2 toggle** — the port pairing (7000/7001) is handled for you
- **Persistent config** — saved to `fclauncher.ini` next to the executable
- **Live output panel** — shows the exact command, process ID and exit code/signal, with mouse-wheel scrolling
- **Resizable, keyboard-friendly GUI** — Tab/Down/Up to move between fields, Enter to launch
- **Cross-platform** — native on Windows; runs the Windows emulator through **Wine** on Linux

## Screenshot

![FBNeo LAN Launcher](image.png)

## How it works

1. On startup the launcher sends a UDP beacon every 2 seconds to your network's broadcast address on port **7500**, advertising your hostname.
2. Other launchers receive it and reply, and each one builds a peer list.
3. When you launch, it runs the FBNeo emulator with a direct-connect argument string using ports **7000** and **7001** (P1 and P2 swap them). The `-w` flag opens the game in a window.
4. The launcher tracks the child process and prints its exit status.

No central server, no port forwarding, no accounts — everything stays on your LAN.

## Requirements

- **Fightcade** installed, with its **FBNeo** emulator (`fcadefbneo.exe`).
- The **same ROM** installed on both PCs, and a compatible emulator version.
- Both players on the **same local network** — broadcast must work (some Wi-Fi APs, guest networks, VLANs and VPNs block it).
- **Windows**: a C99 compiler + make (w64devkit) and raylib.
- **Linux**: `wine`, raylib, a C compiler, make, and `zenity` or `kdialog` for the folder picker. The emulator is still the Windows `fcadefbneo.exe`, run through Wine.

## Build

### Windows (w64devkit)

```sh
make
```

raylib must be visible to the compiler (w64devkit setups often include it). If it isn't, set `RAYLIB_DIR` to your raylib folder and pass matching `LDFLAGS`, as the CI does:

```bat
set "RAYLIB_DIR=%USERPROFILE%\raylib\raylib-6.0_win64_mingw-w64"
make CFLAGS="-Iinclude -I%RAYLIB_DIR%\include -O2 -Wall -Wextra -std=c99" LDFLAGS="-L%RAYLIB_DIR%\lib -lraylib -lopengl32 -lgdi32 -lwinmm -lshell32 -lole32 -lws2_32 -liphlpapi -mwindows"
```

### Linux

Install raylib and the GUI/dev headers, then build:

```sh
# Debian/Ubuntu example (raylib from https://github.com/raysan5/raylib or the texus PPA)
sudo apt install build-essential libraylib-dev libgl-dev libx11-dev
make
```

Output: `bin/fclauncher.exe` on Windows, `bin/fclauncher` on Linux.

The GitHub Actions workflow builds both targets and uploads them as artifacts.

## Usage

1. Click **Browse** and select your **Fightcade folder** (the one containing `emulator/fbneo`).
2. Pick a **ROM** from the dropdown (`.zip` files are scanned automatically).
3. Set the **Peer IP** manually, or click **Scan** and choose a peer from *Peers on LAN*.
4. Choose **P1** or **P2** — the other player must pick the opposite side.
5. Click **LAUNCH GAME**.

The panel at the bottom shows the command, the game's PID and, when it ends, the exit code. Scroll with the mouse wheel. Press `Esc` to close the peer list.

## Configuration file

Settings are saved automatically (about one second after a change) to `fclauncher.ini`, next to the executable:

```ini
# FBNeo LAN Launcher config

fightcade_dir = C:\Fightcade
rom = kof98
peer_ip = 192.168.0.42
player = 0
```

If no directory has been saved yet, the `FIGHTCADE_DIR` environment variable is used as a fallback.

## Troubleshooting

**"No peers found"**
- Allow inbound **UDP 7500** in the firewall on both PCs.
- Make sure both machines are on the same subnet and that the network allows broadcast.
- Keep both launchers open while scanning — discovery beacons run continuously.

**A peer appears, but the game can't connect**
- Allow **7000** and **7001** (UDP/TCP) between the two machines.
- Confirm one side is **P1** and the other is **P2**.
- Confirm both have the exact same ROM and a compatible FBNeo build.

**Linux specifics**
- The folder picker needs `zenity` or `kdialog`.
- ROMs are read from `<fightcade_dir>/ROMs/FBNeo ROMs/` on Linux, while on Windows the path is `<fightcade_dir>\emulator\fbneo\ROMs\`.
- If `wine` is not on your `PATH`, the launcher cannot start the emulator.

## Related projects

- **[FBNeo LAN Launcher for macOS](https://github.com/rupertkock/fbneo-lan-launcher-macos)** by [@rupertkock](https://github.com/rupertkock) — an independent macOS launcher that uses the same FBNeo direct-connect argument format. Use it if you play on a Mac.

## Disclaimer

This project is not affiliated with or endorsed by Fightcade or FBNeo. It is only a front end that launches software you already have installed. Use only ROMs you are legally allowed to use.

## License

[MIT](LICENSE) © nitsuboy
