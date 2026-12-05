<div align="center">

# Orbit

**One app. Many tools. You decide what to focus on.**

A command center for your Mac, Windows and Linux PC, built around the idea that you shouldn't open six apps to get one day done. Pick a workspace, and Orbit becomes the thing you are doing right now: your apps and folders, your tasks, your timer, your computer's health.

[![macOS](https://img.shields.io/github/v/release/carvalhobfr/orbit-releases?label=macOS&logo=apple)](https://github.com/carvalhobfr/orbit-releases/releases/latest) [![Windows · Linux · Steam Deck](https://img.shields.io/badge/Windows%20%C2%B7%20Linux%20%C2%B7%20Steam%20Deck-0.9.4%20beta-orange)](https://github.com/carvalhobfr/orbit-releases/releases/tag/desktop-v0.9.4) [![Downloads](https://img.shields.io/github/downloads/carvalhobfr/orbit-releases/total)](https://github.com/carvalhobfr/orbit-releases/releases)

**Download:** [**macOS**](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.4/Orbit-0.9.4-macos.zip) · [**Windows**](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.4/Orbit-Desktop-0.9.4-windows-x64-setup.exe) · [**Linux .deb**](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.4/Orbit-Desktop-0.9.4-linux-x86_64.deb) · [**Linux .rpm**](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.4/Orbit-Desktop-0.9.4-linux-x86_64.rpm) · [**Linux / Steam Deck AppImage**](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.4/Orbit-Desktop-0.9.4-linux-x86_64.AppImage)

[All downloads and notes](#downloads) · [Website](https://matheuscarvalho.me/orbit)

**English** · [Português (BR)](README.pt-BR.md)

</div>

## Downloads

| Edition | Status | Download |
| --- | --- | --- |
| Orbit 0.9.4 for macOS | **Beta** — macOS 14 or later (stable: [0.9.0](https://github.com/carvalhobfr/orbit-releases/releases/latest)) | [Download (.zip)](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.4/Orbit-0.9.4-macos.zip) |
| Orbit Desktop 0.9.4 for Windows | **Beta** — Windows 10/11 x64 | [Installer (.exe)](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.4/Orbit-Desktop-0.9.4-windows-x64-setup.exe) · [MSI](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.4/Orbit-Desktop-0.9.4-windows-x64.msi) |
| Orbit Desktop 0.9.4 for Linux | **Beta** — x86_64 | [DEB](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.4/Orbit-Desktop-0.9.4-linux-x86_64.deb) · [RPM](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.4/Orbit-Desktop-0.9.4-linux-x86_64.rpm) · [AppImage](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.4/Orbit-Desktop-0.9.4-linux-x86_64.AppImage) · [Flatpak 0.9.3](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.3/Orbit-Desktop-0.9.3-linux-x86_64.flatpak) |
| Orbit for Steam Deck 0.9.4 | **Beta** — AppImage or Flatpak (Desktop and Game Mode) and a Decky Loader plugin | [AppImage](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.4/Orbit-Desktop-0.9.4-linux-x86_64.AppImage) · [Flatpak 0.9.3](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.3/Orbit-Desktop-0.9.3-linux-x86_64.flatpak) · [Decky plugin](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.4/Orbit-Desktop-0.9.4-decky-x86_64.zip) |

Every system is on 0.9.4 and these are **betas**: they passed the automated build and install checks but are not yet tried on a real Windows PC, a real GNOME/KDE session or a Steam Deck. What is new and what was checked are in the [0.9.4 beta release notes](https://github.com/carvalhobfr/orbit-releases/releases/tag/desktop-v0.9.4). Verify downloads with [SHA256SUMS](https://github.com/carvalhobfr/orbit-releases/releases/download/desktop-v0.9.4/SHA256SUMS). Nothing is digitally signed, so Windows SmartScreen warns on first run (More info → Run anyway).

## Orbit Desktop 0.9.1 Preview

| Feature | Preview status | Scope or limitation |
| --- | --- | --- |
| Palette as a launcher | Available | Apps, Steam games, window switcher, quick tools, power actions with confirmation, KDE Connect, Peek and a ruler |
| Palette, calculator, currency, tasks, notes and snippets | Available | Snippets paste into the app in front with Enter |
| Timers, pomodoro, world clocks and Keep Awake | Available | Shared floating countdown and sounds; Keep Awake can end with sleep |
| Favorites board and workspaces | Available | Widgets; drop apps, folders and links; folder cards list their contents |
| Files: bulk rename, converter, image/PDF/video/audio tools | Available | Rename has Undo; media tools use FFmpeg on your system |
| Ask: AI conversations, voice and reading aloud | Available | Your own provider keys; screen reading uses your own Tesseract |
| Storage map and cleanup | Available | Cache catalog; anything removed goes to the Trash after confirmation |
| Clipboard history | Partial | Opt-in; on Wayland it needs the compositor's data control (KDE has it) |
| Window placement | Partial | From the palette on X11 and Windows |
| Steam Deck | Preview | Full-screen Gaming Mode driven by the gamepad, and a Quick Access panel through Decky |
| Device integrations, widgets and sync with the Mac app | Not available | Native Mac features; the editions keep separate local data |

Data stays local: `%APPDATA%\orbit-desktop\` on Windows, `~/.local/share/orbit-desktop/` on Linux (`~/.var/app/dev.orbit.desktop/` in the Flatpak). No telemetry, account or automatic sync. The screenshots and feature descriptions below show the **native Mac edition**.

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/dashboard-dark.png">
  <img src="images/dashboard-light.png" alt="Orbit's main window: favorites of the current workspace">
</picture>

## Your focus, one click away

Orbit is not a single-purpose utility. It is a hub with a lot of rooms, and **you choose which one is open**.

- **Workspaces set the scene.** "Work", "Studio", "Side project": each one is a set of apps, folders and links. Switch workspace and everything you need is a click away. Switching never launches anything by itself.
- **The menu bar panel is yours to arrange.** Drag its blocks into the order you want, remove the ones you don't use, add them back later. It can hold your workspace switcher, favorites, a currency converter, Mac Health readings, a running timer and your clipboard status.
- **A command palette for everything.** Press **⌃⌥Space** and type: jump to a workspace, convert `100 eur in brl`, find a note, add a task, ask the assistant.

<table>
<tr>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/menubar-dark.png">
  <img src="images/menubar-light.png" alt="The menu bar panel with the blocks you chose">
</picture>
<br><sub><b>The menu bar panel</b>, arranged your way</sub>
</td>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/palette-convert-dark.png">
  <img src="images/palette-convert-light.png" alt="The command palette converting a currency while you type">
</picture>
<br><sub><b>The command palette</b>: convert, search, jump</sub>
</td>
</tr>
</table>

## What's inside

### Get things done
- **Tasks** with due dates written the way you say them (English and Portuguese), **quick notes** and **snippets**, with export to Obsidian and Apple Notes.
- **Clock**: countdown timers (`25m`, `1h30`, `10:00`), a pomodoro cycle with your own lengths, and world clocks by city.
- **Currency** with daily ECB reference rates, cached for offline use, and exact decimal math (no floating-point rounding).
- **Clipboard history**, opt-in and local.
- **Widgets** for currency, tasks, favorites, an overview and the clock.

### Ask, by text or voice
- A **rule-based assistant** that understands plain English and Portuguese commands, by typing or by voice (hold **⌃⌥V**; recognition runs on the device).
- An optional **AI research panel** (**⌃⌥A**) that can use your **Claude** or **ChatGPT** plan, or your own API keys. AI is off until you turn it on.
- An optional **[Conclave](https://github.com/carvalhobfr/conclave-ai)** companion that opens its local review cockpit for a folder you grant.

### Look after your Mac
- **Live readings**: CPU, memory, storage, battery, network, thermal state.
- **Disk map**: a treemap of your home folder you can walk into, with live progress while it scans and the last map kept to open at once.
- **Clean up safely**: caches and build folders go to the **Trash**, never straight to deletion, and only after you review a preview and confirm.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/health-map-dark.png">
  <img src="images/health-map-light.png" alt="The disk map: a treemap of the home folder with the largest folders highlighted">
</picture>

### New in 0.9

- **Devices.** Your iPhone and iPad over a cable or Wi-Fi sync: battery health (charge, cycles, maximum capacity), storage, apps by size with the data each app keeps, the Finder backups on this Mac, an hourly battery and storage history, a battery widget and a menu bar block, and opt-in low and charged notifications. Reading is the default: nothing is installed, copied or paired.
- **Accessories** (opt-in): the charge of your AirPods, Magic Keyboard, Mouse and Trackpad, and game controllers.
- **Mac Health, further:** a checkup with plain explanations, a smart scan that tells you where to look first, app sizes, last use, uninstall and update checks, startup items, duplicates and old large files, and disk map search, filters and external drives.
- **Files:** a file converter with actions, PDF, video and audio tools, and bulk rename with preview and Undo.
- **Everyday:** pick a color or copy text from the screen, month and next meeting in the panel, Keep Awake, pomodoro presets, a sound for each timer, and new widgets and Control Center controls.

## Principles

- **Local first.** Your data stays on your Mac. **No telemetry, no accounts, no analytics.**
- **Read first, change second.** Scans only measure. Anything that removes something is explicit, previewed and, where possible, recoverable from the Trash.
- **Secrets stay in the Keychain**, never in the app's database.
- **Native.** SwiftUI and AppKit, a monochrome design that respects Reduce Motion and Increased Contrast, English and Brazilian Portuguese.

## Install

1. Open the [latest release](../../releases/latest) and download `Orbit-<version>.zip`.
2. Unzip it and move `Orbit.app` to your **Applications** folder.
3. These builds are **not notarized by Apple**, so the first time you open Orbit macOS will refuse. Go to **System Settings → Privacy & Security** and choose **Open Anyway**.

Requires **macOS 14 or later**.

## Good to know

- **Updating:** Orbit tells you when a newer version is published (Settings → Updates) and opens its release page. Download it and replace the app in Applications. Orbit never downloads or installs anything by itself.
- **Permissions are asked for when a feature needs them**: notifications, microphone and Full Disk Access (only to map your whole home folder without prompts). macOS may ask again after an update.
- **Widgets** show "Open Orbit to sync" in these builds, because sharing data with a widget needs an Apple developer team in the signature.

## About this repository

This repository only holds the downloadable builds and this page; the source code is private. Orbit's in-app update check reads the latest release here. Each release lists what changed and how to install it. Screenshots are made from sample data.
