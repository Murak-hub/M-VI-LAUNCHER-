# M-VI Launcher

A Windows launcher and runtime for playing your own Xbox Series copy on PC — built to fix the crashes that stop other launchers at the menu.

> **Unofficial fork of VODKA / larp.** Not affiliated with or endorsed by the game's developer or publisher. This repository contains no game files, game code, or assets. You need your own copy of the game.

## Why M-VI Launcher?

### Crash fixes
- **Language selector crash** (`0xc0000005` at `+0x56edab`, read `0xe`): a built-in VEH guard catches the exact null-pointer fault and lets you into the game instead of freezing at the menu.
- **Loading crash** (`0x80000003` at `+0x4da6315`, dstorage zlib errors `0x8007000d`): game file verification detects damaged or incomplete files (including zero-filled holes) before you play, so a bad download is caught in seconds — not after 14 minutes of loading.

### Features
- Game file verification with per-file results and repair hints
- SSD / HDD storage modes for smooth loading on any drive
- 2560×1080 ultrawide support, plus standard resolutions
- Texture/streaming and VRAM-aware settings for stable performance
- Clean dark-blue interface: Play, PC Setup, Settings, Runtimes, Console, Donate
- Diagnostics toggles and one-click log export for easy troubleshooting
- Standalone exe — no dev tools needed

## Requirements
- Windows 10/11 x64
- NVIDIA GeForce RTX GPU
- Your own copy of the game

## Support development
Donations are voluntary, unlock nothing, and support M-VI Launcher development only: https://ko-fi.com/djmurak

## License
GPL-3.0-or-later. M-VI Launcher is a modified fork of VODKA (skuza-oss/vodka) and larp (larpcity/larp); original credits are preserved in the app's Credits page. Full corresponding source is published with every release.
