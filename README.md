<div align="center">

<img src="assets/readme/hero.png" width="880" alt="SwiftTab in the Windows taskbar with media, sticky notes, shelf, weather, and earbuds pills">

# SwiftTab

**The ultimate dynamic taskbar companion & productivity island for Windows 11 & 10.**

[![Release](https://img.shields.io/github/v/release/SeNsXD/Swift-Tab?style=flat-square&color=0078D4)](https://github.com/SeNsXD/Swift-Tab/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2011%20%7C%2010-0078D4?style=flat-square&logo=windows)](https://github.com/SeNsXD/Swift-Tab)
[![Downloads](https://img.shields.io/github/downloads/SeNsXD/Swift-Tab/total?style=flat-square&color=2ea44f)](https://github.com/SeNsXD/Swift-Tab/releases)

SwiftTab seamlessly docks into your Windows taskbar, presenting intelligent status pills and expandable flyout cards for your media playback, weather, earbuds, clipboard history, file shelf, and sticky notes.

[**Download Latest Release**](#-installation) &nbsp;·&nbsp;
[Features](#-features) &nbsp;·&nbsp;
[Settings](#-settings--customization) &nbsp;·&nbsp;
[Keyboard Shortcuts](#-keyboard-shortcuts--gestures)

</div>

<br>

---

## 🌟 Highlights

<div align="center">
<img src="assets/readme/pills.png" width="880" alt="SwiftTab pills: media, sticky notes, earbuds battery, shelf, and weather">
</div>

* **Hardware-Accelerated & Lightweight**: Direct Win32 and Direct2D rendering engineered for tiny memory usage and smooth responsiveness with minimal background overhead.
* **Fluid 60/120/144Hz Animations**: Smooth spring dynamics, cubic-bezier transitions, and native Windows 11 Acrylic materials that match your desktop aesthetic.
* **Intuitive Wheel Carousel**: Scroll your mouse wheel directly over the taskbar pill to effortlessly glide between your active media, sticky notes, clipboard stash, and file shelf.
* **Smart Taskbar Integration**: Cleanly positions itself alongside centered or left-aligned Windows 11 & 10 taskbar icons, with automatic compensation for taskbar buttons and tray overflow.
* **Fullscreen Friendly**: Automatically conceals itself when playing games, delivering presentations, or watching videos in full screen (with custom application rules).

---

## ✨ Features

### 🎵 Media & Synchronized Lyrics
* **Universal Compatibility**: Works seamlessly with Spotify, YouTube Music, Apple Music, Tidal, SoundCloud, web browsers, and any app using Windows Media Sessions.
* **Dynamic Palette Extraction**: Extracts vibrant color gradients directly from the current track's album art.
* **Real-time Equalizer**: 4-bar audio visualizer that syncs dynamically with your Windows accent color.
* **Live Synced Lyrics**: Real-time scrolling lyrics sourced automatically while listening.
* **Audio Output Switcher**: Switch playback between earbuds, headphones, or speakers right from the media card.
* **Transport Controls**: Play/pause, track skip, previous track, seek bar, and dedicated volume/mute controls.

### 🌤️ Weather & Alerts
* **Compact Taskbar Chip**: Real-time temperature display and weather condition glyph beside the pill.
* **Hourly Forecast Card**: Detailed hour-by-hour forecast, precipitation chances, and atmospheric data.
* **Dynamic Weather Accents**: Sky condition coloring that mirrors sunshine, rain, snow, or thunderstorms.
* **Hazard & Rain Warnings**: Proactive alerts for incoming rain, storms, or extreme wind.

### 🎧 Headphones & Earbuds
* **Battery Percentages**: View independent battery levels for left and right earbuds as well as standard Bluetooth headphones.
* **Noise Control**: Toggle between Active Noise Cancellation (ANC), Ambient Sound, and Off on supported earbuds.
* **Quick Disconnect**: Disconnect your Bluetooth audio device directly from the card without digging through Windows Settings.

### 📋 Clipboard
* **Visual Stash**: Quickly preview your recently copied text clippings, web URLs, and image captures.
* **Pinning**: Pin frequently needed snippets (code snippets, addresses, boilerplates) to keep them permanently at the top.
* **Plain Text Pasting**: Re-copy any formatted snippet as clean plain text with one click.
* **Privacy Focused**: Everything is stored locally on your machine with easy one-click history clearing.

### 📁 Shelf
* **Transient File Stash**: Drag files directly onto the taskbar pill to hold them in a temporary shelf, then drag them out anywhere whenever you're ready.
* **Auto Screenshot Capture**: Automatically collects newly captured screenshots into the shelf for rapid sharing.
* **Built-in Power Tools**: One-click OCR text extraction from images, image downscaling, batch Zip archive creation, and native Windows Share.

### 📝 Sticky Notes
* **Instant Taskbar Notes**: Keep your quick thoughts, todo lists, and draft texts right inside your taskbar.
* **Multiline Editor**: Full multiline cursor navigation with arrow keys (<kbd>↑</kbd>, <kbd>↓</kbd>, <kbd>←</kbd>, <kbd>→</kbd>), selection, copy/paste, and undo.
* **Auto-Save Everywhere**: Automatically persists all notes locally on every keystroke — never lose a thought.
* **Floating & Translucent**: Float a note anywhere on your screen with customizable translucency so you can reference instructions while typing in another app.
* **Quick Note Shortcut**: Middle-click the pill or click `+ New Note` to instantly create a new note.

---

## 🎨 Settings & Customization

<div align="center">
<img src="assets/readme/settings.png" width="880" alt="SwiftTab Settings window showing Appearance and the 6 core activities">
</div>

* **Pill Sizing**: Choose between **Small** (Compact, 78%) and **Normal** (Standard, 88%) sizing to match your taskbar density.
* **Visual Material**: Customize Acrylic blur, darkness, saturation, and custom accent colors (or sync automatically with your desktop wallpaper).
* **Behavior & Startup**: Toggle Windows startup launch, tray icon single/double click actions, and hover activation.
* **Fullscreen Exceptions**: Configure custom app exclusion rules to specify exactly which apps should or shouldn't conceal the pill during fullscreen mode.

---

## ⌨️ Keyboard Shortcuts & Gestures

| Shortcut / Gesture | Action |
|---|---|
| **Click Pill** | Open or dismiss the current companion card |
| **Mouse Wheel on Pill** | Cycle smoothly through active activities in the stack |
| **Middle-Click Pill** | On Notes: Create new note &middot; On Media: Play / Pause |
| **Right-Click Pill** | Context menu (New note, clear notes, Bluetooth, settings) |
| **<kbd>↑</kbd> / <kbd>↓</kbd> Arrow Keys** *(in Note)* | Multiline note cursor navigation with column memory |
| **<kbd>Ctrl</kbd> + <kbd>F</kbd>** *(in Settings)* | Search settings and options |
| **<kbd>Ctrl</kbd> + <kbd>K</kbd>** *(in Settings)* | Open Settings Command Palette |

---

## 📥 Installation

### Option 1: Native Setup Installer (Recommended)
1. Download `swifttab-setup.exe` from the latest [**GitHub Releases**](https://github.com/SeNsXD/Swift-Tab/releases/latest).
2. Run the installer. It installs locally to `%LOCALAPPDATA%\Programs\SwiftTab` without requiring administrator privileges.
3. Configure your preferences and you're good to go!

*For silent installation:*
```powershell
swifttab-setup.exe --quiet
```

### Option 2: Portable Archive
1. Download `SwiftTab-v1.0.2-portable.zip` from [**GitHub Releases**](https://github.com/SeNsXD/Swift-Tab/releases/latest).
2. Extract anywhere and launch `swifttab.exe`.

### Option 3: Microsoft Store Package
* Download `SwiftTab.msix` from the release assets or install directly from the Microsoft Store.

---

<div align="center">
<sub>Crafted with ❤️ for Windows users who love clean, fast, and fluid desktop software.</sub>
</div>
