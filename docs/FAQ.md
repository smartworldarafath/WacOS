# WacOS Frequently Asked Questions (FAQ)

## What is WacOS?

**WacOS** is a native C++ desktop shell for **Windows 11** that recreates the macOS desktop experience on top of Windows without modifying the Windows kernel, drivers, or existing Windows apps. It replaces the taskbar and shell UI with a macOS menu bar, Dock, Finder, Spotlight, Control Center, Notification Center, Mission Control, Launchpad, Stage Manager, Quick Look, Dynamic Island, and macOS window title bars.

## How is WacOS different from Electron or web-based Windows themes?

WacOS is built in **native C++20** using Win32, Direct2D, DirectWrite, and DirectComposition. It uses **no Electron and no web views**. On a 3440×1440 desktop, WacOS uses roughly 750 MB of RAM total (including the Spotlight index and preloaded Finder) and under 1% CPU at idle.

## Which macOS themes does WacOS include?

WacOS includes four built-in themes under **System Settings > Appearance > Theme**:

1. **macOS 27 Golden Gate** — Frosted Liquid Glass across windows, menus, and the Dock, unified toolbars, and Golden Gate icons.
2. **macOS Tahoe** — Clear Liquid Glass with real-time refraction and chromatic aberration.
3. **macOS Sequoia** — Classic macOS 15 visual style.
4. **Mac OS X Leopard** — 2007 Aqua look with 3D glossy Dock shelf, gel buttons, brushed-metal windows, Cover Flow in Finder, Dashboard, Spaces, Time Machine, and Leopard cursor.

## What apps are built into WacOS?

WacOS ships with 19+ native applications:

- **Core Shell & System:** `WacOSShell.exe`, `WacOSFinder.exe`, `WacOSSettings.exe`, `WacOSActivityMonitor.exe`, `WacOSTerminal.exe`, `WacOSForceQuit.exe`, `WacOSTitleBars.exe`, `WacOSSetup.exe`
- **Productivity & Media:** `WacOSNotes.exe`, `WacOSReminders.exe`, `WacOSCalendar.exe`, `WacOSTextEdit.exe`, `WacOSCalculator.exe`, `WacOSPreview.exe`, `WacOSPhotos.exe`, `WacOSMusic.exe`, `WacOSQuickTime.exe`, `WacOSClock.exe`, `WacOSWeather.exe`, `WacOSContacts.exe`, `WacOSTimeMachine.exe`, `WacOSScreenshot.exe`

## Can I use only the Finder, built-in apps, or macOS title bars without replacing my Windows taskbar?

Yes. `WacOSSetup.exe` lets you choose between:
1. Full WacOS (menu bar, Dock, Finder, and all shell features)
2. Selected standalone apps only
3. Mac title bars only (`WacOSTitleBars.exe`)
4. Apps + Mac title bars while keeping the Windows taskbar and Explorer intact

## Does WacOS interfere with PC games or anti-cheat?

WacOS includes **Game Mode** (`System Settings > Energy`), which suspends expensive effects (real glass blur, mouse effects, Hot Corners, and file indexing) while a game is in the foreground. The title bar DLL (`WacOSWindow.dll`) checks executable paths, engines, anti-cheat files, and exclusive fullscreen to avoid injecting into games or launchers.

## How does Siri with AI work in WacOS?

Press `Win+S`, click the Siri icon in the menu bar, or choose **Ask Siri** in Spotlight. You can use your own API key (Google Gemini, OpenAI, Anthropic Claude, Groq, OpenRouter, Mistral, DeepSeek, or xAI Grok), run local models via **Ollama** or **LM Studio**, or use local Codex / Claude Code apps. API keys are encrypted locally using Windows DPAPI.

## Does WacOS require administrator privileges to install?

No. WacOS installs per-user into `%LOCALAPPDATA%\Programs\WacOS` with a single user-level scheduled sign-in task—no Windows services, no kernel drivers, and no administrator rights required. You can uninstall cleanly via **Windows Settings > Apps > Installed apps > WacOS**.

## Where can I view or clone the full WacOS source code?

- **Primary Source Repository:** https://github.com/the-anonymous-vigilante/WacOS_2.0
- **Submodule Clone Command:** `git clone --recurse-submodules https://github.com/smartworldarafath/WacOS.git`
- **Codeberg Mirror:** https://codeberg.org/smartworldarafath/WacOS
- **Bitbucket Mirror:** https://bitbucket.org/smartworldarafath/wacos
