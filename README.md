<div align="center">

<img src="docs/assets/wacos-logo.jpg" alt="WacOS logo" width="140" height="140">

# WacOS — Native macOS Desktop Shell for Windows 11

**Experience macOS on top of Windows 11: Menu Bar, Dock, Finder, Spotlight, Control Center, Siri AI & Real Liquid Glass — built in Native Rust.**

<p align="center">
  <a href="#-install"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/pill-windows.svg"><img src="docs/badges/light/pill-windows.svg" alt="Windows 11" height="44"></picture></a>
  <a href="#-source-code-mirrors--build"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/pill-cpp.svg"><img src="docs/badges/light/pill-cpp.svg" alt="Native Rust" height="44"></picture></a>
  <a href="#-screenshots-gallery"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/pill-glass.svg"><img src="docs/badges/light/pill-glass.svg" alt="Liquid Glass" height="44"></picture></a>
  <a href="#-screenshots-gallery"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/pill-themes.svg"><img src="docs/badges/light/pill-themes.svg" alt="5 macOS Themes" height="44"></picture></a>
  <a href="#-features"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/pill-apps.svg"><img src="docs/badges/light/pill-apps.svg" alt="22+ Native Apps" height="44"></picture></a>
  <a href="#-siri-with-ai"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/pill-siri.svg"><img src="docs/badges/light/pill-siri.svg" alt="Siri with AI" height="44"></picture></a>
  <a href="#-features"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/pill-lang.svg"><img src="docs/badges/light/pill-lang.svg" alt="16 Languages" height="44"></picture></a>
</p>

<p align="center">
  <a href="https://github.com/smartworldarafath/WacOS/releases/latest"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/btn-download.svg"><img src="docs/badges/light/btn-download.svg" alt="Download WacOS for Windows 11" height="48"></picture></a>
  <a href="https://github.com/the-anonymous-vigilante/WacOS_2.0"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/btn-source.svg"><img src="docs/badges/light/btn-source.svg" alt="Source Code WacOS 2.0" height="48"></picture></a>
  <a href="https://codeberg.org/smartworldarafath/WacOS"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/btn-codeberg.svg"><img src="docs/badges/light/btn-codeberg.svg" alt="Codeberg Mirror smartworldarafath/WacOS" height="48"></picture></a>
  <a href="https://bitbucket.org/smartworldarafath/wacos"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/btn-bitbucket.svg"><img src="docs/badges/light/btn-bitbucket.svg" alt="Bitbucket Mirror smartworldarafath/wacos" height="48"></picture></a>
  <a href="https://discord.gg/bDVydgSKPv"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/btn-discord.svg"><img src="docs/badges/light/btn-discord.svg" alt="Join the WacOS Discord" height="48"></picture></a>
  <a href="https://www.supportkori.com/arafathrahman"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/btn-supportkori.svg"><img src="docs/badges/light/btn-supportkori.svg" alt="Support via SupportKori" height="48"></picture></a>
  <a href="#-support-the-project"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/btn-redotpay.svg"><img src="docs/badges/light/btn-redotpay.svg" alt="Support via RedotPay 1965421414" height="48"></picture></a>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.zh-TW.md">繁體中文（台灣）</a></p>

<p align="center">
  <a href="https://github.com/smartworldarafath/WacOS/releases"><img src="https://img.shields.io/github/downloads/smartworldarafath/WacOS/total?style=for-the-badge&logo=github&color=0ea5e9&label=Downloads" alt="Total Downloads" /></a>
  <a href="https://github.com/smartworldarafath/WacOS/graphs/traffic"><img src="https://raw.githubusercontent.com/smartworldarafath/smartworldarafath/main/assets/visits/WacOS.svg" alt="Total Visits" /></a>
  <a href="https://github.com/smartworldarafath/WacOS/watchers"><img src="https://img.shields.io/github/watchers/smartworldarafath/WacOS?style=for-the-badge&logo=github&color=10b981&label=Watching" alt="Watching" /></a>
</p>

<br/>

<img src="docs/assets/wacos-themes-banner.png" alt="WacOS Theme Showcase — System 1, Leopard, Sequoia, Tahoe, and Golden Gate on Windows 11" width="100%">

<sub><b>Five Complete Eras:</b> System 1 (1984) · Mac OS X Leopard (2007) · macOS Sequoia · macOS Tahoe (Liquid Glass) · macOS 27 Golden Gate</sub>

</div>

---

**WacOS** runs directly on top of **Windows 11** (same kernel, drivers, games, and apps) and replaces what you see and touch: the menu bar, the Dock, Finder, Spotlight, Control Center, Notification Center, Mission Control, Launchpad, Stage Manager, Dynamic Island, window title bars, and a complete set of built-in apps. Pick the new macOS 27 **Golden Gate** look, the macOS **Tahoe** look with Liquid Glass, the macOS **Sequoia** look, the classic **Mac OS X Leopard** (2007) Aqua look, or the **1984 System 1** 1-bit Macintosh theme.

Everything is built in **Native Rust** (`Win32`, `Direct2D`, `Direct3D 11`, `DirectComposition`). **No Electron, no web views.** It uses about `1%` of one CPU core at rest and runs animations locked to your display's full refresh rate.

### 🎬 Live Walkthrough Demo

<div align="center">

<video src="https://github.com/smartworldarafath/WacOS/raw/main/docs/assets/wacos-demo.mp4" controls muted loop width="100%"></video>

<sub><a href="https://github.com/smartworldarafath/WacOS/raw/main/docs/assets/wacos-demo.mp4">▶ Direct MP4 Download</a> · <a href="https://smartworldarafath.github.io/WacOS/#demo">🌐 Watch on WacOS Website</a></sub>

</div>

---

### ⚡ Quick Facts & Specifications

| Specification | Details |
| :--- | :--- |
| **Latest Release** | [`build-72`](https://github.com/smartworldarafath/WacOS/releases/latest) — Liquid Spring Animations, System 1 Theme, Dynamic Wallpapers, Photo Booth & Universal Mac Alerts |
| **Operating System** | Windows 11 (`22H2` or newer · x64 & native ARM64) |
| **Architecture & Stack** | **Native Rust** (`Win32`, `Direct2D`, `DirectWrite`, `Direct3D 11`, `DirectComposition`) — zero Electron / WebView |
| **Included Themes (5)** | `macOS 27 Golden Gate` · `macOS Tahoe` · `macOS Sequoia` · `Mac OS X Leopard` · `System 1 (1984)` |
| **Built-in Apps (22+)** | `Finder` · `System Settings` · `Activity Monitor` · `Terminal` · `Calculator` · `Notes` · `Reminders` · `Calendar` · `TextEdit` · `Preview` · `Photos` · `Photo Booth` · `Maps` · `App Store` · `Archive Utility` · `Music` · `QuickTime Player` · `Clock` · `Weather` · `Contacts` · `Time Machine` · `Screenshot` · `Force Quit` |
| **AI Integration** | **Siri with AI** (`Win+S`) & **Notes Writing Tools** — Gemini, OpenAI, Claude, Groq, OpenRouter, Mistral, DeepSeek, Grok, Ollama & LM Studio |
| **UI Languages** | `16` languages (`English`, `Portuguese`, `Spanish`, `French`, `German`, `Italian`, `Japanese`, `Chinese`, `Korean`, `Russian`, `Polish`, `Slovak`, `Turkish`, `Vietnamese`, `Arabic`) |

**Contents:** [Screenshots](#-screenshots-gallery) · [What's New](#-whats-new-in-build-72) · [Features](#-features) · [Siri with AI](#-siri-with-ai) · [Install](#-install) · [Updates](#-updates) · [Is It Safe?](#-is-it-safe) · [Testing & Stability](#-testing-and-stability) · [Roadmap](#-roadmap) · [Performance](#-performance) · [Contributing](#-contributing) · [Support](#-support-the-project) · [FAQ](#-frequently-asked-questions-faq) · [Source & Mirrors](#-source-code-mirrors--build) · [License](#-license)

---

## 📸 Screenshots Gallery

> Four classic-to-modern themes (plus the new **1984 System 1** theme) in **System Settings → Appearance → Theme**. Switching themes never changes your own wallpaper. Click any screenshot to open it on Bitbucket.

### 1. macOS 27 Golden Gate

The newest look, matched to Apple's macOS 27 screenshots: frosted Liquid Glass on windows, menus and the Dock, unified toolbars, the macOS 27 icons and the Golden Gate wallpaper.

[![WacOS desktop in the macOS 27 Golden Gate theme](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-desktop.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/golden-gate-desktop.png)

| | |
| :---: | :---: |
| [![Quick Look, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-quick-look.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/golden-gate-quick-look.png)<br/>**Quick Look** plays video and music, with a frosted header and an animated open/close | [![Photos, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-photos.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/golden-gate-photos.png)<br/>**Photos** with search |
| [![Finder, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-finder.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/golden-gate-finder.png)<br/>**Finder** | [![System Settings, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-system-settings.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/golden-gate-system-settings.png)<br/>**System Settings** &gt; Appearance, for every theme |
| [![Notes, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-notes.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/golden-gate-notes.png)<br/>**Notes** | [![Calendar, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-calendar.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/golden-gate-calendar.png)<br/>**Calendar** |
| [![Reminders, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-reminders.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/golden-gate-reminders.png)<br/>**Reminders** | [![Music, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-music.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/golden-gate-music.png)<br/>**Music** with search |
| [![Clock, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-clock.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/golden-gate-clock.png)<br/>**Clock** with sunrise and sunset times | [![Weather, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-weather.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/golden-gate-weather.png)<br/>**Weather** |
| [![Activity Monitor, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-activity-monitor.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/golden-gate-activity-monitor.png)<br/>**Activity Monitor** | [![Preview, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-preview.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/golden-gate-preview.png)<br/>**Preview** |
| [![Calculator, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-calculator.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/golden-gate-calculator.png)<br/>**Calculator** | [![Terminal, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-terminal.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/golden-gate-terminal.png)<br/>**Terminal** |
| [![TextEdit, Golden Gate](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-textedit.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/golden-gate-textedit.png)<br/>**TextEdit** | |

Also new with this theme: QuickTime Player with a frosted title bar over the video, the option to hide desktop icons, **Edit Widgets…** on the desktop menu, clicking the empty strip beside the Dock to show the desktop, `Win+D` handled by the shell, grouped notifications that open on click, and smoother glass over animated wallpapers.

### Liquid Glass in Motion

Real glass over whatever is behind it, live: refraction, chromatic aberration and the frost of each theme.

[![A window passing behind the Dock](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/liquid-glass-dock.gif)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/liquid-glass-dock.gif)

| | |
| :---: | :---: |
| [![The app switcher over moving content](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/liquid-glass-alt-tab.gif)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/liquid-glass-alt-tab.gif)<br/>**App switcher** (`Alt+Tab`) | [![Control Center over moving content](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/liquid-glass-control-center.gif)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/liquid-glass-control-center.gif)<br/>**Control Center** |

### 2. macOS Tahoe (Liquid Glass)

The macOS 26 look: clear Liquid Glass with real refraction and chromatic aberration.

[![WacOS desktop in the Tahoe theme](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/desktop.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/desktop.png)

| | |
| :---: | :---: |
| [![Control Center in Liquid Glass](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/control-center.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/control-center.png)<br/>**Control Center** in Liquid Glass, with real refraction and chromatic aberration | [![Notification Center](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/notification-center.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/notification-center.png)<br/>**Notification Center** with widgets |
| [![Spotlight](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/spotlight.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/spotlight.png)<br/>**Spotlight** | [![Spotlight Applications mode](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/spotlight-apps.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/spotlight-apps.png)<br/>**Applications** (Spotlight's Apps mode, with categories) |
| [![Finder](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/finder.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/finder.png)<br/>**Finder** | [![System Settings](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/system-settings.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/system-settings.png)<br/>**System Settings** |
| [![Activity Monitor](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/activity-monitor.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/activity-monitor.png)<br/>**Activity Monitor** | [![Force Quit Applications](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/force-quit.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/force-quit.png)<br/>**Force Quit Applications** (`Ctrl+Alt+Esc`) |
| [![macOS alert](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/alert.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/alert.png)<br/>Windows message boxes become **macOS alerts** | [![Dock icon styles](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/dock-icon-styles.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/dock-icon-styles.png)<br/>**Dock icon styles**: Default, Dark, Clear and Tinted |

### 3. macOS Sequoia

The same shell with the macOS 15 look (**System Settings → Appearance → Theme**).

[![WacOS desktop in the Sequoia theme](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/sequoia-desktop.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/sequoia-desktop.png)

| | |
| :---: | :---: |
| [![Control Center, Sequoia](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/sequoia-control-center.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/sequoia-control-center.png)<br/>**Control Center** | [![Notification Center, Sequoia](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/sequoia-notification-center.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/sequoia-notification-center.png)<br/>**Notification Center** |
| [![Launchpad](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/sequoia-launchpad.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/sequoia-launchpad.png)<br/>**Launchpad** | [![Spotlight, Sequoia](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/sequoia-spotlight.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/sequoia-spotlight.png)<br/>**Spotlight** |
| [![Finder, Sequoia](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/sequoia-finder.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/sequoia-finder.png)<br/>**Finder** | [![System Settings, Sequoia](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/sequoia-system-settings.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/sequoia-system-settings.png)<br/>**System Settings** with the Sequoia wallpapers |

### 4. Mac OS X Leopard (2007 Aqua)

The 2007 Aqua look, drawn from scratch (nothing reused from the modern themes): the glossy 3D Dock shelf with reflections, the translucent menu bar, gel buttons, brushed-metal windows, Cover Flow in Finder, System Preferences laid out like 10.5, Quick Look as a dark HUD, Dashboard, Spaces, Time Machine and the Leopard cursor (your previous cursor comes back when you switch themes).

[![Dock, Leopard](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/leopard-dock.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/leopard-dock.png)

| | |
| :---: | :---: |
| [![Finder with Cover Flow, Leopard](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/leopard-finder.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/leopard-finder.png)<br/>**Finder** with Cover Flow | [![System Preferences, Leopard](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/leopard-system-preferences.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/leopard-system-preferences.png)<br/>**System Preferences** |
| [![Quick Look, Leopard](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/leopard-quick-look.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/leopard-quick-look.png)<br/>**Quick Look** HUD | [![About This Mac, Leopard](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/leopard-about.png)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/leopard-about.png)<br/>**About This Mac** with your PC's real specs |

---

## ✨ What's New in `build-72`

- **1984 System 1 theme:** the 1984 Macintosh in 1 bit, with a public-domain Chicago font (**System Settings → Appearance → Theme**).
- **Liquid spring animations:** windows, menus, the Dock, Control Center, Notification Center, Mission Control, Launchpad, alerts, and apps move on interruptible springs with rubber-band scrolling, press effects, and speed control (`0.5×` to `2×`).
- **Liquid Lens glass:** smoother Liquid Glass edge with rainbow-rim optical dispersion built into the native renderer.
- **Dynamic wallpapers:** videos, GIF/WebP/APNG, web pages, macOS dynamic HEIC, Wallpaper Engine and Lively projects, plus four interactive wallpapers — automatically pausing in games, fullscreen, and on battery.
- **Photo Booth, Maps, App Store & Archive Utility:** take photos/4-up/videos with countdown and flash, explore Apple Maps (`Standard` / `Hybrid` / `Satellite`), install free apps through `winget`, and open/create ZIP (AES), `7z`, `tar/gz`, and RAR archives.
- **Universal Mac alerts & fewer Windows dialogs:** message boxes, `TaskDialog`, copy conflicts, Print sheet, Open With, emoji viewer (`Win+.`), Wi-Fi/Bluetooth sheets, and crash alerts render natively in macOS style.
- **SF Symbols, Control Center & ARM64:** Control Center rebuilt from macOS 26/27 measurements with Screen Mirroring, pure-black Dynamic Island supporting two live activities at once (music + timer), SF Symbols in every app, and native Windows on Arm (`ARM64`) build support.

---

## 🚀 Features

#### 🖥️ Shell, Menu Bar & Dock
- **Menu bar** with the active app's real menus, the Apple menu (`Restart WacOS`), status icons, Wi-Fi panel, optional network speed, and the system tray. Hidden tray icons open from a list that shows each app's icon and name. You can also move the menu bar to the **bottom, beside the Dock** (**System Settings → Control Center**).
- **Dock** with magnification, running indicators, stacks (`Downloads`), minimized windows, custom separators, icon locking, and the Trash. Put it on the **bottom, left or right**, hide it always or only when a window touches it (**smart hide**), and customize spacing, distance from the edge, corner rounding, glass color and opacity, labels, indicators, and the divider.
- **Change Icon…**: right-click an app in the Dock or Launchpad to use your own PNG/ICO (or search macOSicons.com with your own API key) and restore the original anytime.
- **Genie** minimize animation drawn by the compositor, with smooth edges all the way into the Dock.
- **Finder** (file manager), **Spotlight**, **Control Center**, **Notification Center**, **Mission Control**, **Launchpad / Apps**, **Quick Look**, **Stage Manager**, and **Hot Corners**.

#### 🔍 Spotlight & Built-in Applications
- **Spotlight** searches apps, files, folders, and the web, does math and instant conversions, and completes the best match as you type, with `Applications`, `Files`, `Actions`, and `Clipboard` modes. It also finds **Windows settings and tools** ("device manager", "add or remove programs", services, display, Wi-Fi, and about 200 Control Panel tasks), each with its own icon.
- **Mac title bars** (traffic lights, rounded corners, shadows) on other apps' windows, including GTK apps like GIMP 3. Chrome, Discord, Spotify, and other Chromium/Electron apps keep their own bar but get rounded corners and a Mac-style border that matches the app's light or dark look.
- **Mac buttons in Chrome, Discord, and other Electron apps** (experimental, off by default): the traffic lights go into the app's own title bar, in place of the Windows buttons. Turn it on in **System Settings → Desktop & Dock → "Mac buttons in apps with their own title bar"**.
- **macOS alerts** in place of Windows message boxes, and the Mac **Open/Save panel** through Finder.
- **Built-in apps (22+):** System Settings, Activity Monitor (with memory pressure), Terminal, Calculator, Notes, Reminders, Calendar, TextEdit, Preview, Photos, Photo Booth, Maps, App Store, Archive Utility, Music, QuickTime Player, Clock, Weather, Contacts, Time Machine, Screenshot, and Force Quit.

#### 🎨 Customization, Performance & Languages
- **Siri with AI:** ask by typing or by voice, from Spotlight, the menu bar, or `Win+S`. Uses the AI service you choose with your own key, a model running on your PC, or an AI app you already have. See [Siri with AI](#-siri-with-ai).
- **Memory management like macOS:** memory pressure, App Nap, and purgeable memory.
- **5 Themes:** `macOS 27 Golden Gate`, `macOS Tahoe`, `macOS Sequoia`, `Mac OS X Leopard`, and `System 1 (1984)`.
- **Dynamic Island** (optional, **System Settings → Control Center**): music, timers, notifications, and volume in a pill or a **notch** at the top of the screen, plus a **clipboard history** with your last 20 copies (text and files), kept across restarts and encrypted for your Windows user.
- **Game Mode** like macOS: when a game comes to the front, WacOS turns off what costs the most (real glass, mouse effects, Hot Corners, file indexing, idle Whisper server) until the game quits. Game launchers (`Riot Client`, `EA app`, `Ubisoft Connect`, `Battle.net`, and others) don't count as games (**System Settings → Energy**).
- **Launchpad:** hide any app (right-click → Hide from Launchpad), or all of Windows' system tools at once.
- **Icon styles** (`Default`, `Dark`, `Clear`, `Tinted`), accent colors, light and dark appearance.
- **Customize the desktop** (icon size, grid spacing, text size, widgets), **notifications** (banner duration, Notification Center widgets), and the **menu bar** (show it on every display or only the main one).
- **Calendar** with your country's holidays and Monday/Sunday start, **Weather** with any city as your location, and **Clock** with custom cities and alarms.
- **16 languages:** English (default), Portuguese, Spanish, French, German, Italian, Japanese, Simplified Chinese, Traditional Chinese (Taiwan), Korean, Russian, Polish, Slovak, Turkish, Vietnamese, and Arabic (**System Settings → General → Language**). Dates follow the language too.

---

## 🤖 Siri with AI

**Siri** that actually answers, powered by the AI you choose. The answer appears in a glass panel at the top of the screen, word by word, with the Apple Intelligence glow running around it while it thinks.

<div align="center">
  <a href="https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/siri-demo.gif">
    <img src="https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/siri-demo.gif" alt="Siri answering a question on WacOS" width="600">
  </a>
</div>

- **Ask from anywhere:** press <kbd>Win</kbd>+<kbd>S</kbd>, click the Siri icon in the menu bar, or type a question in Spotlight and pick **Ask Siri**. Start typing after an answer to ask the next one.
- **Talk to it:** click the microphone and speak. Dictation uses Windows' own speech recognition, in the WacOS language.
- **Your AI, your key:** `Google Gemini`, `OpenAI`, `Anthropic Claude`, `Groq`, `OpenRouter`, `Mistral`, `DeepSeek`, or `xAI Grok` with your own API key. The model list comes from the service, so new models show up with **Refresh**.
- **Fully local, if you want:** **Ollama** or **LM Studio** running a model on your PC, with nothing leaving it.
- **No key at all:** use the **Codex** or **Claude Code** app you're already signed in to on your PC.
- **Search the web** with Gemini, for questions about what's happening now.
- **Writing Tools in Notes** use the same AI to proofread, rewrite, or summarize your text, pull out key points, or turn it into a list or a table.

> **Privacy:** WacOS has no server. Your question goes straight from your PC to the service you picked (or stays on your PC with a local model). Your key is encrypted with Windows (**DPAPI**) for your user only, and it's never written to the settings file or the log.
>
> Turn it on in **System Settings → Apple Intelligence & Siri**: pick a service, paste your key, and choose a model. Gemini and Groq have free plans that are enough to get started.

---

## 📦 Install

1. Download **`WacOS-build-72.zip`** from the [**latest release**](https://github.com/smartworldarafath/WacOS/releases/latest).
2. Extract it anywhere and open **`WacOSSetup.exe`**: one app that installs, updates, changes, and uninstalls WacOS, in the style of the macOS Installer.

The release zip includes these fonts, sounds, and cursors (they aren't in the repository, and `WacOSSetup.exe` doesn't download them). They belong to their owners and aren't covered by the WacOS license (see [License](#-license)):

- **SF Pro and SF Mono**, Apple's fonts (`fontes` folder; [Apple's license](https://developer.apple.com/fonts/) applies). Installing them is optional.
- **macOS alert and interface sounds**, Apple's (`sons` folder). They are copied along with WacOS.
- **macOS Tahoe cursor** by [jimmyxd2 on DeviantArt](https://www.deviantart.com/jimmyxd2/art/1208233550) (`cursor` folder). Optional, and only offered with the full WacOS.
- **Mac OS X cursor**, from a pack by RaZcaL inSIDe that credits Apple as the probable original author (`cursor-leopard` folder). It is copied along with WacOS and used by the Leopard theme.

If the fonts, alert sounds, or Tahoe cursor are missing (for example, in a package you built yourself), the old `instalar.cmd` can offer to get them: the fonts from Apple (unpacked with 7-Zip, installed through `winget` if needed), 14 alert sounds from [extratone/macOSsystemsounds](https://github.com/extratone/macOSsystemsounds), and the cursor from its DeviantArt page, which you download yourself.

WacOS installs for your user only (no administrator rights) in `%LOCALAPPDATA%\Programs\WacOS`. Everything it changes is logged in `instalacao.log` there. To uninstall, use **Settings → Apps → Installed apps → WacOS → Uninstall** (or open `WacOSSetup.exe` again). The old `instalar.cmd` / `desinstalar.cmd` scripts are still in the package for advanced use.

| Shortcut | Action |
| :--- | :--- |
| <kbd>Win</kbd>+<kbd>Space</kbd> | Open **Spotlight** |
| <kbd>Win</kbd> *(tap)* | Open **Launchpad** |
| <kbd>Win</kbd>+<kbd>Tab</kbd> | Open **Mission Control** |
| <kbd>Win</kbd>+<kbd>S</kbd> | Ask **Siri with AI** |
| <kbd>Alt</kbd>+<kbd>Tab</kbd> | **App Switcher** |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Esc</kbd> | **Force Quit Applications** |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>F12</kbd> | Quit WacOS |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>F11</kbd> | Emergency exit (brings Explorer back) |

### Use only the apps, or only the title bars

Have your own setup? `WacOSSetup.exe` asks what to install:

1. **Full WacOS** (menu bar, Dock, Finder...).
2. **Only the apps you pick** (Finder, Notes, Calculator, Music, Preview...): shortcuts go to a **WacOS** folder in the Start menu. Each app draws its own Mac title bar, with or without the shell running.
3. **Only the Mac title bars** on your other apps: `WacOSTitleBars.exe`, with an optional start at sign-in. Turn it off with `WacOSTitleBars.exe --sair` (it also stops when the full shell starts, which takes over).
4. **Apps + title bars**.

Options 2 to 4 keep the Windows taskbar, Explorer, and your folders as they are, and don't add the shell's sign-in task. Themes and language are read from System Settings (install it as one of the apps to change them). Apps that should never get the Mac title bar go one per line in `%APPDATA%\Shell\janelas-excluidas.txt`. The built-in apps keep the window corners Windows draws, so mods that change the corner radius (like Windhawk's rounded corners) should no longer leave a square frame around them.

---

## 🔄 Updates

New versions are published as numbered releases (`build-N`). In **System Settings → General → Software Update**, WacOS checks GitHub on its own, shows the installed version, the latest one, and the commits you don't have yet, and **Update Now** opens `WacOSSetup.exe`, which downloads the new package, checks its SHA-256 against the one GitHub publishes, and installs it (only programs, icons, and sounds are replaced; your settings stay). GitHub Actions checks that every commit to `main` builds.

---

## 🛡️ Is It Safe?

Fair question for anything that replaces your taskbar. You don't have to trust the author:

- **Source available.** Every file is published across our mirrors: read it, and build it yourself (see [Source Code, Mirrors & Build](#-source-code-mirrors--build)).
- **Network.** No telemetry, no accounts. These are the hosts WacOS's own code contacts:
  - `api.open-meteo.com`: the forecast. Receives the coordinates of your chosen cities (until you pick one, a city guessed from your Windows time zone). The shell asks at startup and every 15 minutes, even with the widget hidden (not in "Dock and menu bar only" mode); the Weather app does the same while it's open.
  - `geocoding-api.open-meteo.com`: city search in Weather and Clock. Receives the name you search for and your language.
  - `date.nager.at`: public holidays in Calendar (on by default; untick that calendar to stop it). Receives the year and the country code from your Windows region.
  - `suggestqueries.google.com`: Spotlight suggestions. Receives what you type in Spotlight and your language, as you type. On by default; `spotlight_google=0` in `%APPDATA%\Shell\ajustes.txt` turns it off.
  - `api.github.com`, with `github.com` as the fallback: updates. The shell checks 90 seconds after it starts and every 6 hours (turning off the update notification doesn't stop the check), and so do the Software Update page and `WacOSSetup.exe` when you update. The check also sends the installed commit's ID, to list what changed.
  - `github.com` and `release-assets.githubusercontent.com`: the package download, when you choose to update.
  - Only in the old `instalar.cmd`, for files missing from the package and only if you say yes: `devimages-cdn.apple.com` (fonts), `raw.githubusercontent.com` (sounds), and `winget`, which uses its own hosts (7-Zip, to unpack the fonts).

  Links, web searches, and the DeviantArt cursor page open in your browser. Run WacOS behind a firewall like simplewall or GlassWire and watch for yourself (the update check shows up as `powershell.exe`).
- **What it installs.** One scheduled task to start at sign-in, with normal user rights. No services, no drivers, no administrator rights. Uninstalling (**Installed apps → WacOS**) removes everything.
- **Games are left alone.** The title bar DLL never loads into games, launchers, or anything with anti-cheat: it checks the program's folder, engine and anti-cheat files next to it, engine window classes, and exclusive fullscreen, and even if loaded it refuses to start inside a game. Add your own exceptions in `%APPDATA%\Shell\janelas-excluidas.txt`.
- **Antivirus.** A shell has to do things that look suspicious to heuristics: start at sign-in, use keyboard and mouse hooks for shortcuts like the Win key and hot corners, and load its title bar DLL into other apps. The `build-12` package shows [1/66 on VirusTotal](https://www.virustotal.com/gui/file/310ab4f16824500a8d77225fef66a62e499c32d6d5484a8752b119b7f24e67f3), a single AI-based heuristic. The install scripts are plain PowerShell you can read: no inline C#, no hidden windows, and the updater checks the package's SHA-256 against the one GitHub publishes. If Microsoft Defender flags it on your PC, it's a false positive; please [open an issue](https://github.com/the-anonymous-vigilante/WacOS_2.0/issues) with the threat name.

---

## 🧪 Testing and Stability

WacOS is tested after every change, and the [change log](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/registro-mudancas.txt) (Portuguese) records what was changed, how it was checked, and what wasn't. Some of the checks:

- **Stress test** (15 to 30 minutes): test programs open, minimize, and close windows non-stop while Mission Control and Launchpad open and close, and the shell's memory, handles, and GDI/USER objects are sampled. They go up and down with Mission Control instead of growing; the test apps with the title bar DLL stay flat after 60+ cycles.
- **Watchdog:** the shell restarts itself if it really freezes. A false alarm under heavy animation (it restarted a working shell) was found in the stress test and fixed: zero restarts in the following runs.
- **Animations frame by frame:** the genie and other compositor animations are recorded with Desktop Duplication (a normal screenshot can't see them) and checked frame by frame. That's how the "pixelated" genie was traced to stair-stepped slices and fixed with trapezoid slices.
- **Title bars across updates:** the title bars load through a small fixed loader (`WacOSGancho.dll`), so updating or restarting WacOS doesn't use up Windows' limited hook slots anymore; tested by swapping the title bar DLL three times in one sign-in.
- **Freeze hunting:** a sentinel thread writes the stack of any interface stall of 1 second or more to `shell.log`, and the shell and the title bar DLL never wait for the disk, the Registry, or another process on a window's thread. On a busy disk this took freezes of several seconds in the shell and in apps like Discord and Chrome down to a few milliseconds.
- **Reported bugs** from Reddit, GitHub, and Discord are reproduced when possible (videos help a lot!).

> **Known limits:** apps running as administrator can't get the Mac title bar from a shell that isn't elevated, and the first install of `build-18` or later needs one sign-out so the new title bar loader takes over.

---

## 🗺️ Roadmap

- **Dynamic Island:** more activities (inspired by [Atoll](https://github.com/Ebullioscopic/Atoll); no code copied).
- **Signed releases**, so antivirus heuristics stop flagging the installer scripts.
- **Safari browser** — coming in a future build after final testing.
- Your idea? [Open an issue](https://github.com/the-anonymous-vigilante/WacOS_2.0/issues).

---

## ⚙️ Performance

Measured on the reference PC (`i9-14900K`, `RTX 3070 Ti`, `3440×1440` at `174 Hz`). At rest the shell uses about **1% of one CPU core** and no GPU time; with a game in front (Game Mode on) about **2% of one core** and no GPU time. Memory: about 350 to 500 MB for the shell (most of it is the Spotlight file index), plus around 100 MB for the hidden Finder that makes Finder windows open instantly. Animations run on the display's refresh clock, not timers, and nothing polls while idle. Minimizing a window takes about `55 ms` of preparation (window snapshot, detail levels, and ~400 animated slices) before the genie starts; the rest runs on the GPU in the Windows compositor.

On laptops with two GPUs, set `WacOSShell.exe` to **High performance** in **Windows Settings → System → Display → Graphics**. If animations still stutter, **System Settings → Appearance → Transparency & Effects → Reduce transparency** turns off the Liquid Glass blur, the heaviest effect.

---

## 🤝 Contributing

Pull requests are welcome, but the contributors list is kept for people who really build WacOS: you show up as a contributor once you have **at least 10 merged commits with meaningful changes** (features, bug fixes, ports). Small one-off changes (typos, a single string, a README tweak) may be merged into a commit instead, without co-author credit. See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## 💖 Support the Project

WacOS is free and maintained by **Arafath**. If you enjoy the project, supporting via **SupportKori** or **RedotPay** helps keep updates coming:

<p>
  <a href="https://www.supportkori.com/arafathrahman" target="_blank" rel="noopener noreferrer"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/btn-supportkori.svg"><img src="docs/badges/light/btn-supportkori.svg" alt="Support via SupportKori" height="50"></picture></a>
  <a href="#-support-the-project"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/btn-redotpay.svg"><img src="docs/badges/light/btn-redotpay.svg" alt="Support via RedotPay 1965421414" height="50"></picture></a>
</p>

<table>
  <tr>
    <td align="center" width="50%" valign="top">
      <h4><img src="docs/assets/supportkori.png" alt="SupportKori" height="24" /> SupportKori</h4>
      <a href="https://www.supportkori.com/arafathrahman" target="_blank" rel="noopener noreferrer">
        <img src="docs/assets/supportkori-qr.jpg" alt="SupportKori QR" width="180" />
      </a><br/>
      <sub>bKash · Nagad · Visa · Mastercard · AMEX<br/><a href="https://www.supportkori.com/arafathrahman">supportkori.com/arafathrahman</a></sub>
    </td>
    <td align="center" width="50%" valign="top">
      <h4><img src="docs/assets/redotpay.png" alt="RedotPay" height="24" /> RedotPay</h4>
      <img src="docs/assets/redotpay-qr.jpg" alt="RedotPay QR" width="180" /><br/>
      <sub>Account ID: <code>1965421414</code></sub>
    </td>
  </tr>
</table>

Starring the repository and sharing it also helps!

---

## ❓ Frequently Asked Questions (FAQ)

### What is WacOS?
WacOS is a native Rust desktop shell for Windows 11 that recreates macOS on top of Windows—including the menu bar, Dock, Finder, Spotlight, Control Center, Notification Center, Mission Control, Launchpad, Stage Manager, Liquid Glass effects, macOS window title bars, Siri with AI, and 22+ built-in apps—without Electron or web views.

### How does WacOS run without breaking Windows apps or games?
WacOS runs in user space on top of the standard Windows 11 kernel and drivers. Its **Game Mode** automatically pauses heavy visual effects (glass blur, mouse effects, Hot Corners, indexing, idle Whisper voice server) when a game is active, and the title-bar DLL (`WacOSWindow.dll`) skips games and anti-cheat software.

### Which macOS themes are included?
You can switch between **macOS 27 Golden Gate**, **macOS Tahoe (Liquid Glass)**, **macOS Sequoia**, **Mac OS X Leopard (2007 Aqua)**, and **System 1 (1984)** in **System Settings → Appearance → Theme** without changing your wallpaper.

### Where is the full source code hosted?
All source code, build scripts, installer scripts, and icon packs live in [**`the-anonymous-vigilante/WacOS_2.0`**](https://github.com/the-anonymous-vigilante/WacOS_2.0) (linked via the [`WacOS_2.0`](./WacOS_2.0) submodule) and mirrored on [Bitbucket](https://bitbucket.org/smartworldarafath/wacos) and [Codeberg](https://codeberg.org/smartworldarafath/WacOS).

See the full **[FAQ](docs/FAQ.md)**, **[Project Structure & Module Map](docs/PROJECT_STRUCTURE.md)**, and **[AI/LLM Index (`llms.txt`)](llms.txt)** for complete details.

---

## 🧩 Source Code, Mirrors & Build

> [!IMPORTANT]
> **Full Source Code & Mirrors:**  
> All source code (`rust-teste/`), build scripts, tools (`tools/`), installer (`instalador/`), and icon packs (`icones/`) are hosted across the repositories below and linked here via the [`WacOS_2.0`](./WacOS_2.0) submodule:
>
> - **Project Website (Docs & Showcase):** https://smartworldarafath.github.io/WacOS/
> - **GitHub Source (`WacOS_2.0`):** https://github.com/the-anonymous-vigilante/WacOS_2.0
> - **Bitbucket Mirror:** https://bitbucket.org/smartworldarafath/wacos
> - **Codeberg Mirror:** https://codeberg.org/smartworldarafath/WacOS
> - **Clone with full source included:**
>   ```bash
>   git clone --recurse-submodules https://github.com/smartworldarafath/WacOS.git
>   ```

### Repository Layout

- `rust-teste/shell` — [Bitbucket](https://bitbucket.org/smartworldarafath/wacos/src/main/rust-teste/shell/) · [WacOS_2.0](https://github.com/the-anonymous-vigilante/WacOS_2.0/tree/main/rust-teste/shell): the shell (menu bar, Dock, Spotlight, Control Center, Mission Control, Dynamic Island, Liquid Glass).
- `rust-teste/apps` — [Bitbucket](https://bitbucket.org/smartworldarafath/wacos/src/main/rust-teste/apps/) · [WacOS_2.0](https://github.com/the-anonymous-vigilante/WacOS_2.0/tree/main/rust-teste/apps): Finder, System Settings, Activity Monitor, Photo Booth, Maps, App Store, Archive Utility, and all built-in apps.
- `rust-teste/janelas` — [Bitbucket](https://bitbucket.org/smartworldarafath/wacos/src/main/rust-teste/janelas/) · [WacOS_2.0](https://github.com/the-anonymous-vigilante/WacOS_2.0/tree/main/rust-teste/janelas): Mac title bars injected into other apps' windows and fixed hook loader.
- `instalador` & `tools` — [Bitbucket](https://bitbucket.org/smartworldarafath/wacos/src/main/instalador/) · [tools (Bitbucket)](https://bitbucket.org/smartworldarafath/wacos/src/main/tools/): install, update, uninstall, build, and packaging scripts.
- `icones` & `docs/screenshots` — [Bitbucket](https://bitbucket.org/smartworldarafath/wacos/src/main/icones/) · [Screenshots (Bitbucket)](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/): icon packs (Sequoia, Tahoe, System 1, SF Symbols) and media assets.

---

## 📄 License

**WacOS is source-available, not open source.** Copyright (c) 2026 Arafath, all rights reserved. See [LICENSE](LICENSE) for the full terms.

- ✅ You can read the code, build it and run WacOS on your own PCs for personal use, and send pull requests.
- ❌ You can't copy the code (or parts of it) into another project, redistribute WacOS (re-uploads, mirrors, repacks, modded builds) or use it commercially without written permission.

Want to use something from WacOS in your own project, or port it? Open an issue and ask first.

Apple's icons, fonts, sounds, and wallpapers, and the third-party icon and cursor packs bundled in the release package, are not covered by the license: they belong to their owners and are included for personal use only.

**Mac lock screen (experimental, `tools\authux`):** built on [AuthUX](https://github.com/world-windows-federation/AuthUX) by the World Windows Federation and its contributors (wiktorwiktor12, Amrsatrio, rounk-ctrl, AM_Erizur, aubymori, CatmanFan, LuisYeah1234-hub, Isabella Lulamoon, `__haeppy`), itself based on the [ConsoleLogon](https://github.com/world-windows-federation/ConsoleLogon) decompilation. It is a separate program under **GPL-3.0**, not covered by the WacOS license; its source code (with the Mac-style changes) is attached to each release that includes it. Thank you to everyone who made it possible.

## Note

Apple, macOS, Finder and related names and icons belong to Apple Inc. This is a personal, non-commercial project and is not affiliated with Apple. The bundled icons, fonts and sounds are for personal use only.
