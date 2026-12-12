<div align="center">

<img src="https://raw.githubusercontent.com/SeNsXD/Swift-Tab/main/assets/readme/hero.png?v=200" width="880" alt="Swift Tab v2.0.0 overview showing its taskbar workspace">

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
<img src="https://raw.githubusercontent.com/SeNsXD/Swift-Tab/main/assets/readme/pills.png?v=200" width="880" alt="Swift Tab taskbar tabs and corner status bar">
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
* **Instant Taskbar Notes**: Keep your quick thoughts, todo lists, and pasted screenshots right inside your taskbar.
* **Image Attachments & Preview**: Paste images directly with <kbd>Ctrl</kbd> + <kbd>V</kbd> and click the square thumbnail to preview full size.
* **Live Auto-Save Indicator**: Persists notes locally on every change with an animated saving status badge.
* **Floating & Translucent**: Float a note anywhere on your screen with customizable translucency while typing in another app.
* **Clean Notes Menu**: Click the Sticky Notes pill to view saved notes or tap `+ New Note` with system-accent styling.

### 📊 Digital Wellbeing & Media Tracker
* **Daily App Usage & Real App Icons**: View a 7-day screen time graph alongside your top apps with their crisp native Windows icons.
* **Weekly Media Tracker**: Browse your most played tracks and top channels/artists over the past week.
* **Corner Bar Carousel**: Scroll on the Weather or startup Brief card to glide smoothly between Weather, Media Tracker, and Digital Wellbeing.

---

## 🎨 Control Center & Customization

<div align="center">
<img src="assets/readme/settings-home.png" width="880" alt="Swift Tab Control Center Home showing active modules and taskbar status">
</div>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/readme/settings-appearance.png" alt="Swift Tab Appearance settings"><br>
      <sub><b>Appearance</b> — Tab size, card size, position, blur &amp; animation speed</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/readme/settings-behavior.png" alt="Swift Tab Behavior settings"><br>
      <sub><b>Behavior</b> — Startup, card closing, fullscreen visibility &amp; exceptions</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/readme/settings-media.png" alt="Swift Tab Media settings"><br>
      <sub><b>Media</b> — Playback controls, tab buttons &amp; media card options</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/readme/settings-bluetooth.png" alt="Swift Tab Bluetooth settings"><br>
      <sub><b>Bluetooth</b> — Connected devices and battery status</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/readme/settings-weather.png" alt="Swift Tab Weather settings"><br>
      <sub><b>Weather</b> — Weather bar, alerts, clock &amp; location</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/readme/settings-clipboard.png" alt="Swift Tab Clipboard settings"><br>
      <sub><b>Clipboard</b> — History, visibility &amp; content type filters</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/readme/settings-shelf.png" alt="Swift Tab Shelf settings"><br>
      <sub><b>Shelf</b> — Watched folders and shared files</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/readme/settings-notes.png" alt="Swift Tab Sticky Notes settings"><br>
      <sub><b>Sticky Notes</b> — Floating behavior, visibility &amp; note shortcuts</sub>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <img src="assets/readme/settings-update.png" alt="Swift Tab Update and About settings" width="880"><br>
      <sub><b>Update and About</b> — Release updates, app version, memory use &amp; community links</sub>
    </td>
  </tr>
</table>

* **Dedicated Support & Update**: Check GitHub Releases directly from Settings with automatic update detection and one-click installer download.
* **Visual Material & Accent Sync**: Customize Acrylic blur, darkness, opacity, or follow your desktop wallpaper / Windows accent color.
* **Smart Activity Sidebar**: Activities automatically appear or hide from the Control Center sidebar based on your Home toggles.
* **Fullscreen Exceptions**: Specify custom executables that keep the pill visible even during fullscreen apps or games.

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
1. Download `SwiftTab-v1.0.5-portable.zip` from [**GitHub Releases**](https://github.com/SeNsXD/Swift-Tab/releases/latest).
2. Extract anywhere and launch `swifttab.exe`.

### Option 3: Microsoft Store Package
* Download `SwiftTab.msix` from the release assets or install directly from the Microsoft Store.

---

<div align="center">
<sub>Crafted with ❤️ for Windows users who love clean, fast, and fluid desktop software.</sub>
</div>
