<div align="center">

<img src="https://raw.githubusercontent.com/SeNsXD/Swift-Tab/main/assets/readme/hero.png?v=300" width="880" alt="Swift Tab v3.0.0 overview showing Digital Wellbeing, Media, Bluetooth Battery, Weather, Sticky Notes, and the live taskbar strip">

# SwiftTab

**The dynamic taskbar companion & productivity island for Windows 11 & 10.**

[![Release](https://img.shields.io/github/v/release/SeNsXD/Swift-Tab?style=flat-square&color=0078D4)](https://github.com/SeNsXD/Swift-Tab/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2011%20%7C%2010-0078D4?style=flat-square&logo=windows)](https://github.com/SeNsXD/Swift-Tab)
[![Downloads](https://img.shields.io/github/downloads/SeNsXD/Swift-Tab/total?style=flat-square&color=2ea44f)](https://github.com/SeNsXD/Swift-Tab/releases)

SwiftTab docks seamlessly into your Windows taskbar, presenting frosted Acrylic tabs and expandable cards for your media playback, weather, Bluetooth & audio devices, clipboard history, file shelf, sticky notes, digital wellbeing, and media tracker.

[**Download Latest Release**](#-installation) &nbsp;·&nbsp;
[Highlights](#-highlights) &nbsp;·&nbsp;
[Features](#-features) &nbsp;·&nbsp;
[Keyboard Shortcuts](#-keyboard-shortcuts--gestures)

</div>

<br>

---

## 🌟 Highlights

<div align="center">
<img src="https://raw.githubusercontent.com/SeNsXD/Swift-Tab/main/assets/readme/pills.png?v=300" width="880" alt="Swift Tab v3.0.0 taskbar tabs and corner status bar">
</div>

* **Hardware-Accelerated & Lightweight**: Direct Win32 and Direct2D rendering engineered for tiny memory usage and smooth responsiveness with minimal background overhead.
* **Fluid Animations & Frosted Acrylic**: Cubic-bezier transitions, unified card rounding, and clean Windows 11 Acrylic blur that matches your desktop wallpaper.
* **Intuitive Wheel Carousel**: Scroll directly over the taskbar tab to switch smoothly between Media, Sticky Notes, Clipboard, and Shelf — or scroll the corner chip between Audio/Bluetooth and Microphone.
* **Smart 4-Stage Taskbar Overflow**: Automatically shrinks Weather, then the Corner Audio chip, then collapses main tabs into compact single-icon tabs when many apps fill your taskbar.
* **Fullscreen Friendly**: Automatically conceals itself during games, presentations, or fullscreen videos (with customizable per-app exceptions).

---

## ✨ Features

### 🎵 Media Playback
* **Universal Media Support**: Works with Spotify, YouTube, YouTube Music, Apple Music, SoundCloud, Twitch, web browsers, and any app using Windows Media Sessions.
* **Clean Acrylic Media Popup**: Frosted Acrylic backdrop with clean album art, circular Play/Pause control, seek bar, multi-source session switching, and per-app volume slider.
* **Click Art to Focus App**: Clicking the album art restores and brings the playing app or matching browser tab straight into focus.
* **Smart Quick-Launch & Auto Return**: Quick-launch Spotify or YouTube right from the card, and automatically return to your playing Media tab after a configurable delay (`3s–60s`).
* **3-Button or Play-Only Tab**: Choose full transport controls or a compact Play-Only tab with a capsule progress ring around Play/Pause and Volume.

### 🌤️ Weather, Alerts & Daily Brief
* **Compact Corner Chip**: Real-time temperature and weather icon beside the audio/mic chip on the taskbar.
* **7-Row Hours & Days Card**: Switch cleanly between Hourly and 7-Day forecasts with precipitation probability `%`, `°C / °F`, and clean air/weather status.
* **Daily Brief & Startup Greetings**: Time-of-day greetings at startup plus a Daily Brief overview combining weather periods, Media Tracker, and Screen time.
* **Hazard & Rain Warnings**: Live taskbar alerts for incoming rain, storms, high wind, heat, frost, or poor air quality.

### 🎧 Bluetooth Battery, Audio & Mic
* **Vertical Color-Coded Battery**: Corner Bluetooth chip shows a crisp vertical battery icon (`50%+` white, `<50%` yellow, `<30%` red) paired with matched device icons (earbuds, headset, speaker, keyboard, mouse) highlighting your lowest-battery device.
* **Battery ↔ Volume Scroll Peek**: Scroll over the corner Output `%` to adjust volume cleanly and switch back automatically after `1.8s`, with locked alignment so digits never shift sideways.
* **Per-Device Disconnect & Output Switcher**: View connected Bluetooth accessories with individual Disconnect buttons, or switch Windows audio input/output devices directly from the popup.
* **Live Microphone Control**: Automatically appears when an app uses your mic (hover shows which app has access; click icon to mute/unmute; click `%` or right-click for Audio Input controls).

### 📋 Clipboard
* **Visual History & Filters**: Filter copied clips across **All**, **Text**, **Images**, and **Links** with clean preview tiles and single-item status display.
* **Pinning, Select & Share**: Pin frequent snippets, Ctrl-click items to multi-select, copy plain text, or share directly through Windows Share.
* **Private & Local**: Stored locally on your machine with one-click right-click Clear or Delete.

### 📁 Shelf
* **Drag-and-Drop File Stash**: Drag files onto the taskbar tab to hold them temporarily, with live file thumbnails when dragging items back out.
* **Watched Shared Folders**: Automatically surfaces incoming shared files and recent screenshots for quick access.
* **Built-in Power Tools**: Image downscaling, OCR text extraction, batch ZIP archiving, and native Windows Share.

### 📝 Sticky Notes
* **Instant Taskbar Notes**: Capture checklists, quick notes, and pasted screenshots (<kbd>Ctrl</kbd> + <kbd>V</kbd>) directly from the taskbar.
* **Docked Rich Editor**: Built-in Bold, Italic, Underline, bulleted list, and image insertion toolbar with a single-row labeled footer (`Edit`/`Done`, `Copy`, `Share`, `Delete`, `All Notes`).
* **Recycle Bin Recovery**: Deleted notes move to the Recycle Bin for up to 30 days or 30 notes with Restore and Empty Bin controls.
* **Floating & Translucent**: Pin a note on screen with optional fade-on-leave translucency while working in other apps.

### 📊 Digital Wellbeing & Media Tracker
* **7-Day Screen Time Graph**: Clean `M–S` bar chart with stacked breakdown bar and top apps featuring cached native Windows icons.
* **Weekly Media Tracker**: Browse listening time, Most Played tracks, and Top Channels & Artists across the week.
* **Smooth Day Selection & Carousel**: Glide smoothly across Weather, Digital Wellbeing, and Media Tracker from the corner bar.

---

## ⌨️ Keyboard Shortcuts & Gestures

| Shortcut / Gesture | Action |
|---|---|
| **Click Tab / Corner Chip** | Open or dismiss the corresponding popup card |
| **Mouse Wheel on Main Tab** | Cycle smoothly through Media, Notes, Clipboard, and Shelf |
| **Mouse Wheel on Corner Chip** | Flip between Audio/Bluetooth & Mic (or adjust volume when scrolled on `%`) |
| **Middle-Click Tab** | On Notes: Create new note &middot; On Media: Play / Pause |
| **Right-Click Menu** | Frosted Acrylic context menu across tray, pills, and card items |
| **<kbd>↑</kbd> / <kbd>↓</kbd> Arrow Keys** *(in Note)* | Multiline note cursor navigation with column memory |
| **<kbd>Ctrl</kbd> + <kbd>F</kbd>** *(in Settings)* | Search settings and options |
| **<kbd>Ctrl</kbd> + <kbd>K</kbd>** *(in Settings)* | Open Settings Command Palette |

---

## 📥 Installation

### Option 1: Microsoft Store (Recommended)
Install directly from the **Microsoft Store** (search for **Swift Tab**) for automatic Store updates.

### Option 2: GitHub Setup Installer
1. Download `swifttab-setup.exe` from the latest [**GitHub Releases**](https://github.com/SeNsXD/Swift-Tab/releases/latest).
2. Run the installer (installs locally to `%LOCALAPPDATA%\Programs\SwiftTab` without administrator privileges).

*For silent installation:*
```powershell
swifttab-setup.exe --quiet
```

---

<div align="center">
<sub>Crafted with ❤️ by XDNOT-Labs for Windows users who love clean, fast, and fluid desktop software.</sub>
</div>
