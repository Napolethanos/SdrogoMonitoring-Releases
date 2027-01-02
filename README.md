<div align="center">

# SdrogoMonitoring

**A clean, lightweight desktop widget to keep an eye on your PC's temperatures, usage, FPS, and top apps — built for Windows 10 & 11.**

[![Latest Release](https://img.shields.io/github/v/release/Napolethanos/SdrogoMonitoring-Releases?style=for-the-badge&color=38BDF8&label=Latest%20Release)](https://github.com/Napolethanos/SdrogoMonitoring-Releases/releases/latest)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64%20%7C%20ARM64)-0F172A?style=for-the-badge&logo=windows&logoColor=38BDF8)](#download)

[**Download v2.2.1**](https://github.com/Napolethanos/SdrogoMonitoring-Releases/releases/latest) · [**What It Shows**](#what-it-shows) · [**Minimal Mode**](#minimal-mode) · [**Customize & OLED Care**](#customize--oled-care) · [**Changelog**](#version-history)

</div>

<p align="center">
  <img src="docs/images/hero-widget-overview.png" alt="SdrogoMonitoring v2.2.1 Desktop Widget" width="100%">
</p>

---

## Download

No installer needed — just download one portable `.exe` from the [**Releases**](https://github.com/Napolethanos/SdrogoMonitoring-Releases/releases/latest) page and run it:

- **Most PCs & Laptops (Intel / AMD)**: `SdrogoMonitoring-v2.2.1.exe`
- **ARM64 Laptops (Snapdragon)**: `SdrogoMonitoring-v2.2.1-arm64.exe`

> **How to start:** Put the `.exe` in any folder and double-click it. Accept the Windows administrator prompt so it can read hardware temperatures, drag the widget wherever you like, and click **`⚙`** to customize it or enable **Start with Windows**.

---

## What It Shows

- **GPU & In-Game FPS**: Usage, temperature, and an automatic **FPS counter** that only appears while gaming (safe with anti-cheat, with an easy list to exclude apps like `OCCT`). In Full View (**`⊟`**), it also shows VRAM, power, Hot Spot, core clock, and fan speed automatically. Click **`▾`** on any GPU for its Top 5 apps.
- **CPU**: Usage and temperature at a glance, plus power, clock speed, and VCore automatically in Full View (**`⊟`**). Click **`▾`** for Top 5 CPU apps.
- **RAM**: Used and total memory. In Full View (**`⊟`**), it also shows your RAM modules, speed (`MHz`), and individual stick temperatures. Click **`▾`** for Top 5 RAM apps.
- **SSD / Storage**: Every drive with its letter (`C:`, `D:`, ...), temperature, and free space matching Windows File Explorer. Click **`▾`** for drive health and read/write speed.

<p align="center">
  <img src="docs/images/modes-comparison.png" alt="Standard View, Compact Mode, and Expandable Drawers" width="100%">
</p>

---

## Minimal Mode

Need an even smaller overlay while gaming? Click the **inward-arrows** button in the top bar to shrink the widget into **Minimal Mode** (no progress bars, only GPU, CPU, RAM, and FPS/ms):

- **Mini Vertical**: Ultra-compact 3-row card (no title, no game name — FPS and `ms` appear right on the GPU line while gaming).
- **Horizontal HUD Bar**: Slim single-line bar for the top or bottom edge of your screen, including the active game name, FPS, and `ms`.
- **Resizable (`75% – 150%`)**: Make both minimal views larger or smaller together from **Customize Widget**, or resize on the fly with **`Shift + Mouse Wheel`**.
- Switch between **Vertical ↔ Horizontal** in 1 click, or expand back to the main widget anytime. Your last chosen minimal layout and screen position are remembered automatically.

<p align="center">
  <img src="docs/images/minimal-mode-showcase.png" alt="SdrogoMonitoring v2.2.1 Minimal Mode — Mini Vertical, Horizontal HUD Bar, Scaling and OLED Pure Black" width="100%">
</p>

---

## Customize & OLED Care

Everything is accessible from the **`⚙`** button in the top-right corner of the widget:

- **Customize Widget**: Resize Minimal views (`75% – 150%`), turn any section on or off, choose individual metrics (usage, temperature, RAM speed, free space), pick which GPUs or SSDs to show, and manage FPS exclusions.
- **Settings & OLED Care**: Adjust transparency, update speed (`1s`–`5s`), toggle **Start with Windows**, check for updates, and enable built-in **OLED burn-in protection**:
  - **Automatic Pixel Drift**: Gently shifts the widget by 4 px every 2 minutes within a small ~24 px area — works even when locked and never changes your saved position.
  - **OLED Pure Black Theme**: Switches the background to true `#000000` (turned-off OLED pixels), removes bright borders, and softens text brightness across every view.
- **Details, Processes & Crash Diagnostics**: Open the 4-tab window with live graphs & session peaks, Top 5 apps for each GPU/CPU/RAM, a built-in **Crash & Errors** tab (reads recent game/app crashes, GPU driver resets, WHEA/BSOD dumps, and Unreal/Unity crash logs on demand with 1-click Copy and your recorded temperatures at crash time), and a clean card-based **Sensor Diagnostics** tab.

<p align="center">
  <img src="docs/images/customization-and-settings.png" alt="Customize Widget, Minimal Scale, Settings with OLED Care, and Per-GPU Top Processes" width="100%">
</p>

<p align="center">
  <img src="docs/images/details-window-live.png" alt="Details Window with Live Charts, Top Processes, Crash Diagnostics and Sensor Diagnostics" width="100%">
</p>

---

## Automatic Updates

SdrogoMonitoring checks for new versions on its own and shows a small green **`⬆ vX.Y`** badge when an update is ready.

- Updates download only the tiny changed part (**~200 KB** instead of the full app), verify the file automatically, and restart the app for you while keeping all your settings.
- After every update, a quick **What's New** window pops up so you immediately know what changed.

<p align="center">
  <img src="docs/images/top-processes-and-updater.png" alt="Top Processes and Automatic Updater" width="100%">
</p>

---

## Version History

<details>
<summary><strong>Click to view changelog (v2.2.1 → v1.8)</strong></summary>

- **v2.2.1**: Fixed false alarms in **Crash & Errors** where old GPU reports stuck in Windows Error Reporting's retry queue (`ReportQueue` / status `2049`) appeared with today's date — SdrogoMonitoring now resolves the real original dump/event date and only displays genuinely recent crashes.
- **v2.2**: Added a dedicated **Crash & Errors** tab in Details (on-demand reader for game/app crashes, GPU driver resets, WHEA/BSOD/Minidump, and Unreal Engine / Unity crash logs, with 1-click Copy and temperature/VRAM correlation at crash time — zero CPU overhead while gaming) and redesigned **Sensor Diagnostics** with clean status cards and a collapsible technical report.
- **v2.1.2**: Fixed an issue where turning off **DIMM sticks/temps** (while SSD was hidden) also hid GPU/CPU hardware details and RAM **Modules & Speed (`MHz`)**. The **Compact / Full View (`⊞`/`⊟`)** button is now independent and keeps all your Customize Widget choices intact.
- **v2.1.1**: **Full View (`⊟`)** now also displays GPU hardware specs (VRAM, Power, Hot Spot, Core, Fans) and CPU specs (Power, Clock, VCore) automatically alongside RAM and SSDs — leaving the **`▾`** drawers on GPU, CPU, and RAM cleanly focused on **Top 5 Apps** only, plus darker sub-panels in OLED Pure Black mode.
- **v2.1**: Added **OLED Care** in Settings (**Automatic Pixel Drift** + **OLED Pure Black `#000000` theme**), plus a global **Minimal Mode size slider (`75% – 150%`)** in Customize Widget (and quick **`Shift + Mouse Wheel`** resizing in Minimal Mode).
- **v2.0**: Added **Minimal Mode** with two switchable layouts (**Mini Vertical** without bars/title/game name + **Horizontal HUD Bar** with game name), inward-arrows toggle button in the header, and automatic memory for your last minimal view and screen position.
- **v1.9.3**: Fixed the "Later" (*Più tardi*) button in the update dialog and added Italian release notes inside the pre-update window while keeping GitHub in English.
- **v1.9.2**: Added RAM modules & frequency (`MHz`) in Full View (`⊟`) with a toggle in Customize Widget, plus an automatic **What's New** summary window after every update.
- **v1.9.1**: Separate Top 5 processes per GPU when multiple GPUs are active, independent `▾` drawer for each GPU, and inline update status inside Settings.
- **v1.9**: Clean `⚙` menu (no more hidden right-click menu), new Customize Widget window, compact dark Settings window, and fast ~180 KB delta updates.
- **v1.8.5**: Fixed a crash when opening the Details window.
- **v1.8.4**: Update window now automatically matches Windows Dark/Light theme, plus minor text and layout fixes.
- **v1.8.3**: Shows only the dedicated GPU by default on dual-GPU PCs, plus a built-in dialog to exclude apps from the FPS counter.
- **v1.8.2**: Added automatic in-app updates from GitHub Releases.
- **v1.8 – v1.8.1**: Rebranded to SdrogoMonitoring, added Top 5 apps (GPU / CPU / RAM), and reduced CPU/RAM usage.

</details>
