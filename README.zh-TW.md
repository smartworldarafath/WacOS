<div align="center">

<img src="docs/assets/wacos-logo.jpg" alt="WacOS 標誌" width="140" height="140">

# WacOS — Windows 11 上的 macOS 風格桌面介面

**以原生 Rust 在 Windows 11 上打造 macOS 風格桌面：選單列、Dock、Finder、Spotlight、控制中心、Siri 與 Liquid Glass。**

> [!IMPORTANT]
> **完整原始碼與版本下載：**[**`the-anonymous-vigilante/WacOS_2.0`**](https://github.com/the-anonymous-vigilante/WacOS_2.0)  
> C++／Rust 原始碼、建置指令碼、工具、安裝程式與圖示資源都在 [`WacOS_2.0`](./WacOS_2.0) 子模組中。
>
> - **專案網站：**[文件與展示頁面](https://smartworldarafath.github.io/WacOS/)
> - **瀏覽完整原始碼：**[the-anonymous-vigilante/WacOS_2.0](https://github.com/the-anonymous-vigilante/WacOS_2.0)
> - **鏡像：**[Codeberg](https://codeberg.org/smartworldarafath/WacOS) · [Bitbucket](https://bitbucket.org/smartworldarafath/wacos)
> - **連同原始碼複製：**`git clone --recurse-submodules https://github.com/smartworldarafath/WacOS.git`

<p align="center">
  <a href="#install"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/pill-windows.svg"><img src="docs/badges/light/pill-windows.svg" alt="Windows 11" height="44"></picture></a>
  <a href="#build"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/pill-cpp.svg"><img src="docs/badges/light/pill-cpp.svg" alt="原生應用程式" height="44"></picture></a>
  <a href="#screenshots"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/pill-glass.svg"><img src="docs/badges/light/pill-glass.svg" alt="Liquid Glass" height="44"></picture></a>
  <a href="#screenshots"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/pill-themes.svg"><img src="docs/badges/light/pill-themes.svg" alt="5 種 macOS 主題" height="44"></picture></a>
  <a href="#features"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/pill-apps.svg"><img src="docs/badges/light/pill-apps.svg" alt="22 種以上原生應用程式" height="44"></picture></a>
  <a href="#siri-with-ai"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/pill-siri.svg"><img src="docs/badges/light/pill-siri.svg" alt="整合 AI 的 Siri" height="44"></picture></a>
  <a href="#features"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/pill-lang.svg"><img src="docs/badges/light/pill-lang.svg" alt="16 種介面語言" height="44"></picture></a>
</p>

<p align="center">
  <a href="https://github.com/the-anonymous-vigilante/WacOS_2.0"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/btn-source.svg"><img src="docs/badges/light/btn-source.svg" alt="WacOS 2.0 原始碼" height="48"></picture></a>
  <a href="https://codeberg.org/smartworldarafath/WacOS"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/btn-codeberg.svg"><img src="docs/badges/light/btn-codeberg.svg" alt="Codeberg 鏡像" height="48"></picture></a>
  <a href="https://bitbucket.org/smartworldarafath/wacos"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/btn-bitbucket.svg"><img src="docs/badges/light/btn-bitbucket.svg" alt="Bitbucket 鏡像" height="48"></picture></a>
  <a href="https://github.com/the-anonymous-vigilante/WacOS_2.0/releases/latest"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/btn-download.svg"><img src="docs/badges/light/btn-download.svg" alt="下載 Windows 11 版 WacOS" height="48"></picture></a>
  <a href="https://discord.gg/bDVydgSKPv"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/btn-discord.svg"><img src="docs/badges/light/btn-discord.svg" alt="加入 WacOS Discord" height="48"></picture></a>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <strong>繁體中文（台灣）</strong></p>

</div>

WacOS 直接執行於 **Windows 11** 之上，不會更換核心、驅動程式、遊戲或既有 Windows 應用程式；它會改變你日常操作的桌面介面，包括選單列、Dock、Finder、Spotlight、控制中心、通知中心、Mission Control、Launchpad、幕前調度、動態島、視窗標題列，以及 22 種以上內建應用程式。可選擇 macOS 27 **Golden Gate**、macOS **Tahoe**（Liquid Glass）、macOS **Sequoia**、經典 **Mac OS X Leopard**（2007）Aqua，或 **System 1**（1984）單色 Macintosh 外觀。

主要元件以原生 **Rust** 建置，使用 Win32、Direct2D、DirectWrite、Direct3D 11 與 DirectComposition，不使用 Electron 或 WebView。閒置時約使用單一 CPU 核心的 1%，動畫可配合顯示器更新率執行。

### 🎬 操作示範

<div align="center">

<video src="https://github.com/smartworldarafath/WacOS/raw/main/docs/assets/wacos-demo.mp4" controls muted loop width="100%"></video>

<sub><a href="https://github.com/smartworldarafath/WacOS/raw/main/docs/assets/wacos-demo.mp4">▶ 下載 MP4</a> · <a href="https://smartworldarafath.github.io/WacOS/#demo">🌐 在 WacOS 網站觀看</a></sub>

</div>

### 快速資訊

| 規格 | 說明 |
|---|---|
| **最新版本** | [`build-72`](https://github.com/smartworldarafath/WacOS/releases/latest)：System 1、Liquid Spring 動畫、動態桌布、Photo Booth 與通用 Mac 提示視窗 |
| **作業系統** | Windows 11（22H2 或更新版本；x64 與原生 ARM64） |
| **架構與技術** | 原生 Rust（Win32、Direct2D、DirectWrite、Direct3D 11、DirectComposition）；不使用 Electron 或 WebView |
| **內建主題（5 種）** | macOS 27 Golden Gate、macOS Tahoe、macOS Sequoia、Mac OS X Leopard、System 1（1984） |
| **桌面核心元件** | 選單列、Dock、Finder、Spotlight、控制中心、通知中心、Mission Control、Launchpad、幕前調度、快速查看、動態島與 Mac 樣式標題列 |
| **內建應用程式（22 種以上）** | Finder、系統設定、活動監視器、終端機、計算機、備忘錄、提醒事項、行事曆、文字編輯、預覽程式、照片、Photo Booth、地圖、App Store、封存工具、音樂、QuickTime Player、時鐘、天氣、聯絡人、Time Machine、截圖與強制結束 |
| **AI 整合** | 整合 AI 的 Siri（`Win+S`）與備忘錄寫作工具；支援 Gemini、OpenAI、Claude、Groq、OpenRouter、Mistral、DeepSeek、Grok、Ollama 與 LM Studio |
| **介面語言（16 種）** | 英文、葡萄牙文、西班牙文、法文、德文、義大利文、日文、簡體中文、繁體中文（台灣）、韓文、俄文、波蘭文、斯洛伐克文、土耳其文、越南文與阿拉伯文；可在「系統設定」>「一般」>「語言」切換 |
| **原始碼與鏡像** | [專案網站](https://smartworldarafath.github.io/WacOS/) · [GitHub 原始碼](https://github.com/the-anonymous-vigilante/WacOS_2.0) · [Codeberg](https://codeberg.org/smartworldarafath/WacOS) · [Bitbucket](https://bitbucket.org/smartworldarafath/wacos) |

<a id="whats-new"></a>

## 最新更新：`build-72`

- 新增 **System 1（1984）** 經典 1-bit Macintosh 主題，採用公眾領域 Chicago 字型，並調整 macOS 27 Golden Gate 主題細節。
- 視窗、選單與 Dock 加入 **Liquid Spring** 彈性動畫，以及 **Liquid Lens** 玻璃折射效果。
- 支援影片、GIF／WebP／APNG、網頁、macOS 動態 HEIC、Wallpaper Engine 與 Lively Wallpaper 動態桌布，並新增四款互動式桌布；遊戲、全螢幕或使用電池時會自動暫停。
- 新增 **Photo Booth**、**地圖**、**App Store** 與 **封存工具**，並補上 QuickTime Player 的霧面標題列。
- Windows 訊息方塊、TaskDialog、檔案複製衝突、列印面板、「開啟方式」、表情符號檢視器、Wi‑Fi／藍牙面板與程式錯誤提示，可改以原生 Mac 樣式呈現。
- 新增 SF Symbols 圖示、控制中心螢幕鏡像，以及可同時顯示兩項即時活動（例如音樂與計時器）的純黑色 Dynamic Island。
- 支援 x64 與原生 ARM64 Windows 11，並改善遊戲模式和顯示器更新率同步。

**內容：**[畫面展示](#screenshots) · [最新更新](#whats-new) · [功能](#features) · [整合 AI 的 Siri](#siri-with-ai) · [安裝](#install) · [安全性](#is-it-safe) · [常見問題](#frequently-asked-questions-faq) · [開發方向](#roadmap) · [支持專案](#support-the-project) · [建置](#build) · [授權條款](#license)

<a id="screenshots"></a>

## 畫面展示

> 📸 所有畫面與影片由 [Codeberg](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots) 託管，另有 [Bitbucket 鏡像](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/screenshots/)。點選圖片可直接前往 Codeberg 查看原圖。

五種主題都能在「系統設定」>「外觀」>「主題」切換；切換主題不會更換你自己的桌布。

### 1. macOS 27 Golden Gate

以 Apple 的 macOS 27 畫面為靈感：視窗、選單與 Dock 採用霧面 Liquid Glass、整合式工具列與 Golden Gate 圖示。

[![Golden Gate 主題的 WacOS 桌面](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-desktop.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/golden-gate-desktop.png)

| | |
|---|---|
| [![Golden Gate 的 Finder](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-finder.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/golden-gate-finder.png) **Finder** | [![Golden Gate 的系統設定](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-system-settings.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/golden-gate-system-settings.png) **系統設定** > 外觀 |
| [![Golden Gate 的備忘錄](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-notes.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/golden-gate-notes.png) **備忘錄** | [![Golden Gate 的行事曆](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-calendar.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/golden-gate-calendar.png) **行事曆** |
| [![Golden Gate 的 Quick Look](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-quick-look.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/golden-gate-quick-look.png) **快速查看** | [![Golden Gate 的活動監視器](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/golden-gate-activity-monitor.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/golden-gate-activity-monitor.png) **活動監視器** |

此主題也加入 QuickTime Player 霧面標題列、桌面圖示顯示選項、桌面選單中的「編輯小工具…」、點選 Dock 旁空白區顯示桌面、由 Shell 處理 `Win+D`、點選群組通知以開啟，以及在動態桌布上更平順的玻璃效果。

### Liquid Glass 動態效果

玻璃會即時呈現背後畫面的折射、色差與不同主題的霧面效果。

[![視窗從 Dock 後方移動](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/liquid-glass-dock.gif)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/liquid-glass-dock.gif)

| | |
|---|---|
| [![在移動畫面上顯示應用程式切換器](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/liquid-glass-alt-tab.gif)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/liquid-glass-alt-tab.gif) **應用程式切換器**（`Alt+Tab`） | [![移動畫面上的控制中心](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/liquid-glass-control-center.gif)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/liquid-glass-control-center.gif) **控制中心** |

### 2. macOS Tahoe（Liquid Glass）

以 macOS 26 為靈感，呈現清透的 Liquid Glass，包含即時折射與色差。

[![Tahoe 主題的 WacOS 桌面](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/desktop.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/desktop.png)

| | |
|---|---|
| [![Liquid Glass 控制中心](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/control-center.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/control-center.png) **控制中心**，含即時折射與色差 | [![通知中心](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/notification-center.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/notification-center.png) **通知中心**與小工具 |
| [![Spotlight](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/spotlight.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/spotlight.png) **Spotlight** | [![Finder](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/finder.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/finder.png) **Finder** |
| [![系統設定](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/system-settings.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/system-settings.png) **系統設定** | [![活動監視器](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/activity-monitor.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/activity-monitor.png) **活動監視器** |

### 3. macOS Sequoia

同一套桌面介面，也可切換為 macOS 15 的外觀。

[![Sequoia 主題的 WacOS 桌面](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/sequoia-desktop.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/sequoia-desktop.png)

| | |
|---|---|
| [![Sequoia 的控制中心](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/sequoia-control-center.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/sequoia-control-center.png) **控制中心** | [![Sequoia 的通知中心](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/sequoia-notification-center.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/sequoia-notification-center.png) **通知中心** |
| [![Launchpad](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/sequoia-launchpad.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/sequoia-launchpad.png) **Launchpad** | [![Sequoia 的 Spotlight](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/sequoia-spotlight.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/sequoia-spotlight.png) **Spotlight** |

### 4. Mac OS X Leopard

以 2007 年 Aqua 風格重新繪製：帶反射效果的亮面 3D Dock、半透明選單列、膠質按鈕、拉絲金屬視窗、Finder Cover Flow、System Preferences、深色 HUD 風格的快速查看、Dashboard、Spaces、Time Machine 與 Leopard 游標。

[![Leopard 主題的 Dock](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/leopard-dock.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/leopard-dock.png)

| | |
|---|---|
| [![Leopard 的 Finder 與 Cover Flow](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/leopard-finder.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/leopard-finder.png) **Finder** 與 Cover Flow | [![Leopard 的系統偏好設定](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/leopard-system-preferences.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/leopard-system-preferences.png) **系統偏好設定** |
| [![Leopard 的快速查看](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/leopard-quick-look.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/leopard-quick-look.png) **快速查看** HUD | [![關於這台 Mac](https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/leopard-about.png)](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/leopard-about.png) **關於這台 Mac**與電腦實際規格 |

### 5. System 1（1984）

以早期 Macintosh 的單色 1-bit 介面為靈感，重現經典黑白桌面、選單列與視窗外觀。可在「系統設定」>「外觀」>「主題」切換；不會影響 Windows 桌布或檔案。

<a id="features"></a>

## 功能

- **選單列**：顯示作用中應用程式的原生選單、Apple 選單、狀態圖示與通知區域。可從清單開啟隱藏圖示；也可將選單列移至 Dock 旁的畫面底部（「系統設定」>「控制中心」）。
- **Dock**：支援放大效果、執行中指示器、堆疊、最小化視窗與垃圾桶。可放在畫面底部、左側或右側，設定自動隱藏、智慧隱藏、間距、邊界距離、圓角、玻璃色彩與透明度、標籤、指示器及分隔線。
- **更換圖示…**：在 Dock 或 Launchpad 中按一下滑鼠右鍵，即可為應用程式換上自己的 PNG／ICO 圖示，也能還原原始圖示。
- **精靈縮小動畫**：由合成器繪製，視窗縮小至 Dock 時邊緣平順。
- **桌面元件**：Finder、Spotlight、控制中心、通知中心、Mission Control、Launchpad、快速查看、幕前調度與螢幕角落快速操作。
- **彈性動畫與 Liquid Glass**：視窗、選單、Dock、控制中心、通知中心、Mission Control、Launchpad、提示視窗與應用程式使用可中斷的彈簧動畫，並支援橡皮筋捲動、按壓回饋與速度調整；Liquid Lens 提供更平順的玻璃邊緣與色散效果。
- **Spotlight**：搜尋應用程式、檔案、資料夾與網頁、計算數學式，並在輸入時自動完成最符合的結果；支援應用程式、檔案、動作與剪貼簿模式。也能搜尋 Windows 設定與工具，例如裝置管理員、程式移除、服務、顯示器、Wi‑Fi 與約 200 項控制台工作。
- **Mac 樣式視窗標題列**：為其他應用程式視窗加上紅黃綠控制鈕、圓角與陰影；涵蓋 GIMP 3 等 GTK 應用程式。Chrome、Discord、Spotify 等 Chromium／Electron 應用程式會保留自己的標題列，但加上符合明暗外觀的圓角與 Mac 樣式邊框。
- **Mac 樣式按鈕**：可選擇讓 Chrome、Discord 與其他 Electron 應用程式以 Mac 控制鈕取代 Windows 按鈕。這項實驗性功能預設關閉，可在「系統設定」>「桌面與 Dock」>「在自有標題列的應用程式中使用 Mac 按鈕」啟用。
- **macOS 提示視窗**：用 Mac 風格提示取代 Windows 訊息方塊，並透過 Finder 顯示 Mac 風格的開啟／儲存面板。
- **內建應用程式**：Finder、系統設定、活動監視器（含記憶體壓力）、終端機、計算機、備忘錄、提醒事項、行事曆、文字編輯、預覽程式、照片、Photo Booth、地圖、App Store、封存工具、音樂、QuickTime Player、時鐘、天氣、聯絡人、Time Machine、截圖與強制結束。
- **整合 AI 的 Siri**：可透過文字或語音提問，從 Spotlight、選單列或 `Win+S` 開啟；使用自己的 API 金鑰、本機模型，或電腦上已安裝的 AI 應用程式。詳見[整合 AI 的 Siri](#siri-with-ai)。
- **類似 macOS 的記憶體管理**：支援記憶體壓力、App Nap 與可清除記憶體。
- **主題**：macOS 27 Golden Gate、macOS Tahoe、macOS Sequoia、Mac OS X Leopard 與 System 1（1984）。
- **動態島**（選用；「系統設定」>「控制中心」）：以膠囊或螢幕頂部瀏海顯示音樂、計時器、通知與音量；另提供最近 20 筆文字與檔案剪貼簿歷史記錄。歷史記錄會跨重新啟動保留，並以 Windows 使用者身分加密。
- **遊戲模式**：遊戲進入前景時，WacOS 會暫停較耗資源的視覺效果（真實玻璃、滑鼠效果、螢幕角落快速操作與檔案索引），直到遊戲關閉。Riot Client、EA app、Ubisoft Connect、Battle.net 等啟動器不會被當成遊戲。可在「系統設定」>「能源」設定。
- **Launchpad**：可隱藏個別應用程式（按一下滑鼠右鍵 >「從 Launchpad 隱藏」），也能一次隱藏所有 Windows 系統工具。
- **外觀自訂**：圖示樣式（預設、深色、透明、著色）、強調色、淺色／深色外觀。
- **桌面與通知自訂**：調整桌面圖示大小、格線間距、文字大小與小工具；設定通知橫幅時間與通知中心小工具；選擇選單列顯示於所有顯示器或僅主顯示器。
- **行事曆、天氣與時鐘**：行事曆支援所在國家的假日以及週一／週日作為一週起始日；天氣可選擇任何城市；時鐘可加入自訂城市與鬧鐘。
- **16 種介面語言**：英文（預設）、葡萄牙文、西班牙文、法文、德文、義大利文、日文、簡體中文、繁體中文（台灣）、韓文、俄文、波蘭文、斯洛伐克文、土耳其文、越南文與阿拉伯文。日期格式也會依語言調整。

<a id="siri-with-ai"></a>

## 整合 AI 的 Siri

WacOS 中的 **Siri** 能透過你選擇的 AI 服務回答問題。回答會在畫面頂端的玻璃面板中逐字顯示；Siri 思考時，面板周圍會出現 Apple Intelligence 光暈效果。

<p align="center"><a href="https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/screenshots/siri-demo.gif"><img src="https://raw.githubusercontent.com/the-anonymous-vigilante/WacOS_2.0/main/docs/screenshots/siri-demo.gif" alt="WacOS 中的 Siri 正在回答問題" width="600"></a></p>

- **隨處提問：**按 `Win+S`、按一下選單列中的 Siri 圖示，或在 Spotlight 輸入問題並選擇「詢問 Siri」。收到回答後可直接輸入下一個問題。
- **語音提問：**按一下麥克風並說話。聽寫使用 Windows 內建語音辨識，並依 WacOS 介面語言運作。
- **使用自己的 AI 與金鑰：**支援 Google Gemini、OpenAI、Anthropic Claude、Groq、OpenRouter、Mistral、DeepSeek 與 xAI Grok。模型清單由服務提供，按一下「重新整理」即可查看新模型。
- **完全在本機執行：**可透過 Ollama 或 LM Studio 執行電腦上的模型，不需將資料送出本機。
- **不需要 API 金鑰：**可使用已在電腦登入的 Codex 或 Claude Code 應用程式。
- **網頁搜尋：**使用 Gemini 搜尋最新資訊。
- **備忘錄寫作工具：**使用相同 AI 校對、改寫或摘要文字、整理重點，或轉成清單與表格。

**隱私：**WacOS 沒有自有伺服器。問題會直接從你的電腦傳送至所選服務；使用本機模型時，資料留在電腦上。API 金鑰會透過 Windows DPAPI 為目前使用者加密，不會寫入設定檔或記錄檔。

在「系統設定」>「Apple Intelligence 與 Siri」啟用功能，選擇服務、貼上金鑰並挑選模型。Gemini 與 Groq 提供足以開始使用的免費方案。

<a id="install"></a>

## 安裝

1. 從 [WacOS 最新版本](https://github.com/smartworldarafath/WacOS/releases/latest)下載 `WacOS-build-72.zip`（或更新版本）。
2. 解壓縮至任意位置並開啟 **`WacOSSetup.exe`**。這個程式可安裝、更新、變更與解除安裝 WacOS，操作方式類似 macOS 安裝程式。

版本壓縮檔包含以下字型、音效與游標（這些資源不在儲存庫中，`WacOSSetup.exe` 也不會下載它們）。資源各自屬於原作者，並不適用 WacOS 授權條款（詳見[授權條款](#license)）：

- **SF Pro 與 SF Mono**：Apple 字型，位於 `fontes` 資料夾；適用 [Apple 字型授權](https://developer.apple.com/fonts/)。安裝與否由你決定。
- **macOS 提示與介面音效**：Apple 音效，位於 `sons` 資料夾，安裝時會一併複製。
- **macOS Tahoe 游標**：由 [DeviantArt 上的 jimmyxd2](https://www.deviantart.com/jimmyxd2/art/1208233550) 提供，位於 `cursor` 資料夾；可選用，僅完整安裝 WacOS 時提供。
- **Mac OS X 游標**：來自 RaZcaL inSIDe 的資源包，並註明 Apple 可能是原作者；位於 `cursor-leopard` 資料夾，安裝時一併複製，供 Leopard 主題使用。

若自行建置的套件缺少字型、提示音效或 Tahoe 游標，舊版 `instalar.cmd` 可在你同意後提供取得方式：從 Apple 取得字型（以 7‑Zip 解壓縮，必要時透過 `winget` 安裝）、從 [extratone/macOSsystemsounds](https://github.com/extratone/macOSsystemsounds) 取得 14 種提示音效，並由你自行從 DeviantArt 頁面下載游標。

WacOS 僅安裝給目前使用者（不需系統管理員權限），路徑為 `%LOCALAPPDATA%\Programs\WacOS`。所有變更都記錄在該資料夾中的 `instalacao.log`。若要解除安裝，請前往 **「Windows 設定」>「應用程式」>「已安裝的應用程式」>「WacOS」>「解除安裝」**，或再次開啟 `WacOSSetup.exe`。套件中仍保留舊版 `instalar.cmd`／`desinstalar.cmd`，供進階使用者操作。

- 結束 WacOS：`Ctrl+Alt+Shift+F12`。
- 緊急結束並重新顯示 Explorer：`Ctrl+Alt+Shift+F11`。

### 只安裝應用程式，或只安裝標題列

若你已有自己的桌面設定，`WacOSSetup.exe` 會讓你選擇安裝內容：

1. **完整 WacOS**（選單列、Dock、Finder 與所有 Shell 功能）。
2. **只安裝指定的應用程式**（Finder、備忘錄、計算機、音樂、預覽程式等）：捷徑會放在「開始」選單中的 **WacOS** 資料夾。各應用程式都有自己的 Mac 樣式標題列，無論 Shell 是否正在執行都能使用。
3. **只為其他應用程式加上 Mac 樣式標題列**：使用 `WacOSTitleBars.exe`，並可選擇在登入時啟動。執行 `WacOSTitleBars.exe --sair` 關閉；完整 Shell 啟動並接管後也會停止。
4. **應用程式與標題列**。

選擇第 2 至第 4 項時，Windows 工作列、Explorer 與資料夾都會維持原樣，也不會新增 Shell 登入工作。主題與語言取自「系統設定」（若要調整，請將它列入安裝的應用程式）。若有應用程式不應使用 Mac 樣式標題列，請在 `%APPDATA%\Shell\janelas-excluidas.txt` 中每行列出一個名稱。

### 更新

新版本會以編號版本（`build-N`）發布。在「系統設定」>「一般」>「軟體更新」中，WacOS 會自動檢查 GitHub、顯示已安裝版本、最新版本以及尚未取得的變更。按一下「立即更新」會開啟 `WacOSSetup.exe`，下載新套件、核對 GitHub 公布的 SHA-256，然後安裝。更新只會替換程式、圖示與音效，不會更動你的設定。GitHub Actions 會確認每次提交至 `main` 的變更都能建置。

<a id="is-it-safe"></a>

## 安全性

如果有程式會取代 Windows 工作列，想先確認安全性很合理。WacOS 提供原始碼，你可以自行檢視與建置（詳見[建置](#build)）。

- **網路連線：**沒有遙測或帳戶登入。WacOS 程式會連線至以下主機：
  - `api.open-meteo.com`：取得天氣預報。會收到你選擇城市的座標；選擇城市前則使用 Windows 時區推測的城市。Shell 啟動時與每 15 分鐘查詢一次；即使隱藏小工具也會查詢（「僅 Dock 與選單列」模式除外）。天氣應用程式開啟時也會查詢。
  - `geocoding-api.open-meteo.com`：供天氣與時鐘搜尋城市，會收到你搜尋的城市名稱及介面語言。
  - `date.nager.at`：取得行事曆國定假日（預設開啟；取消勾選該行事曆即可停止），會收到年份與 Windows 地區的國家代碼。
  - `suggestqueries.google.com`：提供 Spotlight 搜尋建議，會隨輸入收到搜尋文字與介面語言。此功能預設開啟；將 `%APPDATA%\Shell\ajustes.txt` 中的 `spotlight_google=0` 設為停用。
  - `api.github.com`（必要時使用 `github.com`）：檢查更新。Shell 啟動 90 秒後與每 6 小時檢查一次；關閉更新通知不會停止檢查。檢查時也會傳送已安裝提交的 ID，以列出變更內容。
  - `github.com` 與 `release-assets.githubusercontent.com`：僅在你選擇更新時下載套件。
  - 舊版 `instalar.cmd` 只會在套件缺少檔案且你同意後連線至 `devimages-cdn.apple.com`（字型）、`raw.githubusercontent.com`（音效）與 `winget` 使用的主機（7‑Zip，用於解壓縮字型）。

  外部連結、網頁搜尋與 DeviantArt 游標頁面都會在瀏覽器中開啟。你也可以使用 simplewall 或 GlassWire 等防火牆觀察連線；更新檢查會以 `powershell.exe` 顯示。
- **安裝內容：**以一般使用者權限建立一項登入時啟動的排程工作；不安裝 Windows 服務、驅動程式，也不需管理員權限。從「已安裝的應用程式」解除安裝 WacOS 會移除所有相關內容。
- **遊戲隔離：**標題列 DLL 不會載入遊戲、啟動器或反作弊軟體。它會檢查程式資料夾、引擎與相鄰反作弊檔案、引擎視窗類別及獨佔全螢幕；即使 DLL 已載入，也會拒絕在遊戲中啟動。可在 `%APPDATA%\Shell\janelas-excluidas.txt` 加入自己的排除項目。
- **防毒軟體：**桌面 Shell 會在登入時啟動，並為快速鍵與螢幕角落操作使用鍵盤／滑鼠掛勾，也會將標題列 DLL 載入其他應用程式；這些行為可能觸發啟發式掃描。build-12 套件在 [VirusTotal](https://www.virustotal.com/gui/file/310ab4f16824500a8d77225fef66a62e499c32d6d5484a8752b119b7f24e67f3) 的檢測結果為 1/66，只有一項 AI 啟發式結果。安裝指令碼是可檢視的 PowerShell；更新程式會核對套件 SHA-256。若 Microsoft Defender 在你的電腦上標記 WacOS，請附上威脅名稱[回報問題](https://github.com/the-anonymous-vigilante/WacOS_2.0/issues)。

## 測試與穩定性

作者會在每次變更後於自己的電腦測試；[變更記錄](https://codeberg.org/smartworldarafath/WacOS/src/branch/main/docs/registro-mudancas.txt)（[Bitbucket 鏡像](https://bitbucket.org/smartworldarafath/wacos/src/main/docs/registro-mudancas.txt)，葡萄牙文）說明變更內容、檢查方式與尚未檢查的項目。測試包括反覆開啟／最小化／關閉視窗的壓力測試、Shell 凍結時的監控與自動重新啟動、動畫逐格檢視，以及更新時標題列 DLL 的載入測試。使用者在 Reddit、GitHub 與 Discord 回報的錯誤也會盡可能重現（提供影片會很有幫助）。

已知限制：以系統管理員身分執行的應用程式無法從未提升權限的 Shell 取得 Mac 樣式標題列；首次安裝 build-18 或更新版本後，需要登出一次，讓新的標題列載入器接手。

<a id="roadmap"></a>

## 開發方向

- **動態島：**加入更多活動功能（參考 [Atoll](https://github.com/Ebullioscopic/Atoll)，未複製其程式碼）。
- **簽署版本：**減少防毒啟發式掃描對安裝指令碼的標記。
- 有新想法嗎？[建立問題回報](https://github.com/the-anonymous-vigilante/WacOS_2.0/issues)。

<a id="support-the-project"></a>

## 支持專案

WacOS 免費提供，由 **Arafath** 維護。若你喜歡這個專案，可透過 **SupportKori** 或 **RedotPay** 支持，協助持續推出更新：

<p>
  <a href="https://www.supportkori.com/arafathrahman" target="_blank" rel="noopener noreferrer"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/btn-supportkori.svg"><img src="docs/badges/light/btn-supportkori.svg" alt="透過 SupportKori 支持" height="50"></picture></a>
  <a href="#support-the-project"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/badges/dark/btn-redotpay.svg"><img src="docs/badges/light/btn-redotpay.svg" alt="透過 RedotPay 支持" height="50"></picture></a>
</p>

<table>
  <tr>
    <td align="center" width="50%" valign="top">
      <h4><img src="docs/assets/supportkori.png" alt="SupportKori" height="24" /> SupportKori</h4>
      <a href="https://www.supportkori.com/arafathrahman" target="_blank" rel="noopener noreferrer">
        <img src="docs/assets/supportkori-qr.jpg" alt="SupportKori QR code" width="180" />
      </a><br/>
      <sub>bKash · Nagad · Visa · Mastercard · AMEX<br/><a href="https://www.supportkori.com/arafathrahman">supportkori.com/arafathrahman</a></sub>
    </td>
    <td align="center" width="50%" valign="top">
      <h4><img src="docs/assets/redotpay.png" alt="RedotPay" height="24" /> RedotPay</h4>
      <img src="docs/assets/redotpay-qr.jpg" alt="RedotPay QR code" width="180" /><br/>
      <sub>帳號 ID：<code>1965421414</code></sub>
    </td>
  </tr>
</table>

為儲存庫按星號並分享專案，也能提供幫助。

<a id="build"></a>

## 建置

完整原始碼與建置指令碼位於 [**`the-anonymous-vigilante/WacOS_2.0`**](https://github.com/the-anonymous-vigilante/WacOS_2.0)，並以 [`WacOS_2.0`](./WacOS_2.0) 子模組連結。建置需求與指令請參閱該儲存庫的 `CONTRIBUTING.md`；目前主要維護的 Rust 版本可使用 `rust-teste\build-rust.ps1 -Unica` 建置。

```powershell
git clone --recurse-submodules https://github.com/smartworldarafath/WacOS.git
cd WacOS\WacOS_2.0
rust-teste\build-rust.ps1 -Unica
```

## 原始碼結構

目前主要維護的是 Rust 版本。完整原始碼、工具、安裝程式、圖示資源與媒體由 [`WacOS_2.0` 子模組](./WacOS_2.0)提供，也可從 [Codeberg](https://codeberg.org/smartworldarafath/WacOS) 與 [Bitbucket](https://bitbucket.org/smartworldarafath/wacos) 瀏覽：

- `rust-teste/shell`：桌面 Shell（選單列、Dock、Spotlight、控制中心、Mission Control、動態島、Liquid Glass 等）。
- `rust-teste/apps`：Finder、系統設定、活動監視器、Photo Booth、地圖、App Store、封存工具與其他內建應用程式。
- `rust-teste/janelas`：其他應用程式視窗的 Mac 樣式標題列與相關掛勾程式。
- `rust-teste/comum`：共用元件、語言字典、圖示名稱、玻璃效果與陰影。
- `instalador`、`tools`：安裝、更新、解除安裝、建置與封裝工具。
- `icones`、`docs/screenshots`：Sequoia、Tahoe、System 1、SF Symbols 圖示資源與媒體。

## 效能

測試設備為作者的電腦（i9-14900K、RTX 3070 Ti、3440×1440／174 Hz）。閒置時 Shell 約使用單一 CPU 核心的 1%，不使用 GPU；遊戲在前景且 Game Mode 開啟時，約使用單一核心的 2%，不使用 GPU。Shell 記憶體約 350–500 MB（大部分是 Spotlight 檔案索引），另有約 100 MB 用於讓 Finder 視窗快速開啟的背景 Finder。動畫依照顯示器更新率執行，不使用閒置輪詢。最小化視窗時，精靈動畫啟動前約需 55 ms 準備視窗快照、細節層級與約 400 個動畫切片；其餘工作由 Windows 合成器在 GPU 上執行。

若筆電有兩張 GPU，可在「Windows 設定」>「系統」>「顯示器」>「圖形」中將 `WacOSShell.exe` 設為**高效能**。若動畫仍不順，可在「系統設定」>「外觀」>「透明度與效果」>「減少透明度」關閉最耗資源的 Liquid Glass 模糊效果。

## 貢獻

歡迎提交 pull request。貢獻者名單保留給實際參與 WacOS 開發的人：至少有 **10 次合併且包含實質變更的提交**（功能、錯誤修正或移植）才會列入。小型單次修改（錯字、單一字串或 README 調整）可能會由維護者合併為自己的提交，因此不一定會列入共同作者。詳情請參閱 [`CONTRIBUTING.md`](https://github.com/the-anonymous-vigilante/WacOS_2.0/blob/main/CONTRIBUTING.md)。

<a id="license"></a>

## 授權條款

**WacOS 提供原始碼，但不是開放原始碼軟體。**Copyright © 2026 Arafath，保留所有權利。完整條款請參閱 [`LICENSE`](LICENSE)。

- ✅ 可閱讀、建置並在自己的電腦上個人使用 WacOS，也可提交 pull request。
- ❌ 未經書面許可，不得將程式碼（或其中一部分）複製到其他專案、重新散布 WacOS（重新上傳、鏡像、重新打包或修改版本），也不得用於商業用途。

若想在自己的專案中使用 WacOS 的內容或進行移植，請先建立 issue 詢問。

Apple 圖示、字型、音效與桌布，以及版本套件中的第三方圖示與游標資源，不適用 WacOS 授權條款；它們仍屬於各自權利人，僅供個人使用。`docs/windhawk/bloqueio-sequoia/` 中的一項 Windhawk mod 衍生自 GPL-3.0 程式碼，並維持 GPL-3.0 授權。

**Mac 鎖定畫面（實驗性，`tools\authux`）：**以 World Windows Federation 及其貢獻者開發的 [AuthUX](https://github.com/world-windows-federation/AuthUX) 為基礎，亦參考 [ConsoleLogon](https://github.com/world-windows-federation/ConsoleLogon) 反編譯版本。這是獨立程式，採 **GPL-3.0** 授權，不適用 WacOS 授權條款；含有此程式的每個版本都會附上加入 Mac 樣式變更的原始碼。感謝所有參與者。

<a id="frequently-asked-questions-faq"></a>

## 常見問題（FAQ）

### WacOS 是什麼？

WacOS 是 Windows 11 上以原生 Rust 建置的桌面 Shell，可重現 macOS 桌面體驗，包括選單列、Dock、Finder、Spotlight、控制中心、通知中心、Mission Control、Launchpad、幕前調度、Liquid Glass、macOS 視窗標題列、整合 AI 的 Siri 與 22 種以上內建應用程式；不使用 Electron 或 WebView。

### WacOS 如何避免影響 Windows 應用程式或遊戲？

WacOS 在標準 Windows 11 核心與驅動程式之上，以使用者模式執行。**遊戲模式**會在遊戲啟動時自動暫停耗資源的視覺效果（玻璃模糊、滑鼠效果、螢幕角落快速操作與索引）；標題列 DLL（`WacOSWindow.dll`）會略過遊戲與反作弊軟體。

### WacOS 內含哪些 macOS 主題？

可在「系統設定」>「外觀」>「主題」切換 **macOS 27 Golden Gate**、**macOS Tahoe（Liquid Glass）**、**macOS Sequoia**、**Mac OS X Leopard（2007 Aqua）** 與 **System 1（1984）**，不會更換你的桌布。

### 完整原始碼在哪裡？

完整原始碼、建置指令碼、安裝指令碼與圖示資源位於 [**`the-anonymous-vigilante/WacOS_2.0`**](https://github.com/the-anonymous-vigilante/WacOS_2.0)，並由 [`WacOS_2.0`](./WacOS_2.0) 子模組連結；另有 [Codeberg](https://codeberg.org/smartworldarafath/WacOS) 與 [Bitbucket](https://bitbucket.org/smartworldarafath/wacos) 鏡像。

更多資訊請參閱[完整 FAQ](docs/FAQ.md)、[專案結構與模組索引](docs/PROJECT_STRUCTURE.md)，以及 [AI／LLM 索引（`llms.txt`）](llms.txt)。

## 注意事項

Apple、macOS、Finder 與相關名稱及圖示均屬 Apple Inc. 所有。本專案為個人非商業專案，與 Apple 無關。隨附圖示、字型與音效僅供個人使用。
