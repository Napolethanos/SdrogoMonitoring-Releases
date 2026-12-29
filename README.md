<div align="center">

# SdrogoMonitoring

**A lightweight, always-on dark glassmorphism hardware & FPS desktop widget for Windows 10/11 (x64 & ARM64).**

[![Latest Release](https://img.shields.io/github/v/release/Napolethanos/SdrogoMonitoring-Releases?style=for-the-badge&color=38BDF8&label=Latest%20Release)](https://github.com/Napolethanos/SdrogoMonitoring-Releases/releases/latest)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64%20%7C%20ARM64)-0F172A?style=for-the-badge&logo=windows&logoColor=38BDF8)](#download--quick-start)
[![Runtime](https://img.shields.io/badge/.NET%2010-Self--Contained%20WPF-1E293B?style=for-the-badge&color=A78BFA)](#download--quick-start)
[![Integrity](https://img.shields.io/badge/SHA--256-Verified-064E3B?style=for-the-badge&color=34D399)](#verify-checksums)

[**Download Latest Release**](https://github.com/Napolethanos/SdrogoMonitoring-Releases/releases/latest) · [**Widget Sections**](#widget-sections-explained) · [**Customization & Settings**](#granular-customization-settings--per-gpu-processes) · [**Details Window**](#dedicated-details-window---details-processes--charts) · [**Delta Auto-Updater**](#in-app-auto-updater-with-binary-delta-patching)

</div>

<p align="center">
  <img src="docs/images/hero-widget-overview.png" alt="SdrogoMonitoring Desktop Widget Anatomy" width="100%">
</p>

---

## Overview

**SdrogoMonitoring** is a native Windows desktop telemetry overlay written in **C# / WPF on .NET 10**. It is distributed as a **single portable self-contained executable** (~76 MB, zero external dependencies, no installer required) with native builds for both **Windows x64** and **Windows 11 ARM64 (Snapdragon)**.

Designed to stay unobtrusive on your desktop while remaining reliable across gaming sessions, multi-monitor setups, standby cycles, and laptops, it combines hardware-level telemetry (`LibreHardwareMonitorLib` + signed **PawnIO** driver + native Win32/WMI/WDDM/DXGI fallbacks) with an **anti-cheat safe ETW FPS monitor**, **granular customization**, and an **in-app binary delta auto-updater**.

### Table of Contents
- [Download & Quick Start](#download--quick-start)
- [Widget Sections Explained](#widget-sections-explained)
- [Display Modes & Inline Drawers](#display-modes--inline-drawers)
- [Granular Customization, Settings & Per-GPU Processes](#granular-customization-settings--per-gpu-processes)
- [Dedicated Details Window (`⚙ → Details, Processes & Charts...`)](#dedicated-details-window---details-processes--charts)
- [Top 5 Processes & In-App Delta Auto-Updater](#top-5-processes--in-app-auto-updater)
- [Hardware Compatibility & System Reliability](#hardware-compatibility--system-reliability)
- [Verify Checksums](#verify-checksums)
- [Version History](#version-history)

---

## Download & Quick Start

Grab the latest binary for your architecture from the [**Releases**](https://github.com/Napolethanos/SdrogoMonitoring-Releases/releases/latest) page:

| File | Architecture | Target Systems | Notes |
| :--- | :--- | :--- | :--- |
| **`SdrogoMonitoring-vX.Y.Z.exe`** | `win-x64` | Windows 10 / 11 (Intel & AMD desktops/laptops) | Single portable `.exe`, self-contained |
| **`SdrogoMonitoring-vX.Y.Z-arm64.exe`** | `win-arm64` | Windows 11 ARM64 (Qualcomm Snapdragon X / 8cx) | Native ARM64 binary, zero PawnIO prompts |
| **`SdrogoMonitoring-vOLD-to-vNEW.*.delta`** | Delta Patch | Existing installations | Lightweight binary delta patch (~180 KB) used automatically by the in-app updater |
| **`SHA256SUMS.txt`** | Checksums | All systems | Official SHA-256 hashes (verified automatically by the updater) |

1. Place the `.exe` in any folder you like (for example `C:\Tools\SdrogoMonitoring\`).
2. Run it — the widget requests Administrator privileges so it can read hardware thermal sensors (CPU, RAM DIMMs, NVMe/SATA SMART).
3. Drag it anywhere on any monitor; position, opacity (`Ctrl + Mouse Wheel` or **Settings**), visible sections/metrics/devices, and preferences are saved automatically in `%LocalAppData%\SdrogoMonitoring\settings.json`.
4. Click **`⚙`** in the widget header (or right-click the System Tray icon) to open **Details, Processes & Charts**, **Customize Widget**, or **Settings** (including UAC-free **Start with Windows**).

---

## Widget Sections Explained

The main overlay stays compact by default and organizes live telemetry into **five clear blocks**:

### 1. Header Bar & Quick Controls
- **Live Status Dot + Version Badge**: Displays `SDROGO MONITORING` alongside the current version pill (`v1.9.2`). When a newer release is published here, a subtle emerald **`⬆ vX.Y`** pill replaces it for 1-click updating.
- **`⊟ / ⊞` Super Compact Mode**: Instantly hides RAM module/DIMM details and the SSD section (closing open drawers) to leave only GPU, CPU, and RAM usage.
- **`📌` Always on Top**: Keeps the overlay above windows and borderless games, protected by an independent 2-second Win32 visibility & Z-order watchdog.
- **`🔒` Lock Position**: Prevents accidental dragging once positioned.
- **`⚙` Unified Dark Menu**: Opens a clean 4-item dark dropdown menu (**Details, Processes & Charts...**, **Customize Widget...**, **Settings...**, and **Exit** — no hidden right-click menu on the widget).
- **`—` Hide to System Tray**: Minimizes cleanly to the dark-themed tray icon (always hidden from `Alt+Tab` via `WS_EX_TOOLWINDOW`) and automatically slows background polling to save CPU.

### 2. GPU Section + Anti-Cheat Safe ETW FPS Bar
- **Smart Dedicated-GPU Selection + Per-GPU Customization**: Hides integrated GPUs by default whenever a discrete GPU is present (while always displaying the single available GPU on laptops/ARM64). From **`⚙ → Customize Widget...`**, you can enable/disable individual GPUs (including showing both dedicated and integrated GPUs side by side) as well as individual metrics (`Usage %`, `Temperature °C`).
- **Automatic FPS & Frametime Strip**: Appears automatically at the bottom of the GPU card **only when a real 3D game or graphics app is rendering** — stays completely hidden on the desktop.
  - Powered by native Windows **ETW** (`DXGI` + `D3D9` + `DxgKrnl` via `Microsoft.Diagnostics.Tracing.TraceEvent`) — **zero DLL injection** and safe with anti-cheat systems.
  - Intelligently filters out web browsers, `msedgewebview2`, Wallpaper Engine, Discord, Spotify, Office apps, and game launchers — plus a built-in **`FPS Exclusions...`** dark dialog (inside **Customize Widget**) where you can type any process name (e.g., `OCCT`) or pick it in 1 click from recently FPS-detected & running apps.
  - Hover for session **Average**, **1% low**, and **0.1% low** FPS. Can be toggled off in **Customize Widget** (completely stops the ETW session for `0%` overhead).
- **Independent Expandable Drawer (`▾`) per GPU**: Each visible GPU has its own independent drawer revealing its **VRAM** bar, **Power (`W`)**, **Hot Spot (`°C`)**, **Core Clock (`MHz`)**, **Fan speed (`RPM / %`)**, and its own live **Top 5 GPU Processes** (matched via DXGI LUID).

### 3. CPU Section
- Displays a clean shortened CPU model (e.g., `Core i5-13600KF`, `Ryzen 7 7800X3D`, `Snapdragon X Elite`), real-time utilization `%`, progress bar, and package temperature `°C` (each metric independently toggleable).
- **Expandable Drawer (`▾`)**: Shows **Power (`W`)**, **Clock (`GHz`)**, **VCore (`V`)**, and live **Top 5 CPU Processes**.

### 4. RAM Section
- Reports true physical memory usage via Win32 `GlobalMemoryStatusEx` (excluding virtual/commit memory), with `Used / Total GB`, `%`, and progress bar.
- **Modules & Frequency (`MHz`) + Per-DIMM Temperatures (Full View `⊟`)**: When Full View is active, displays the real cached `Win32_PhysicalMemory` configuration & speed (`Moduli: 2×16 GB • DDR5` + `6000 MHz` pill, zero extra CPU overhead) together with individual DDR5/DDR4 DIMM thermal sensors (`DIMM #1`, `DIMM #3`, ...) — or cleanly by itself on laptops & ARM64 without DIMM sensors. Individually toggleable in **Customize Widget**.
- **Expandable Drawer (`▾`)**: Dedicated to live **Top 5 RAM Processes** by Working Set.

### 5. SSD / Storage Section
- Lists every connected NVMe and SATA drive (individually toggleable in **Customize Widget**) with its **Windows drive letter (`C:`, `D:`, ...)**, model name, and live temperature `°C`.
- **File Explorer-Matching Free Space**: Progress bar + exact free/total readout (`237 GB free / 464 GB`) using `Math.Floor` truncation to match Windows File Explorer.
- **Expandable Drawer (`▾`)**: Displays remaining **SMART/NVMe Health (`%`)** and real-time **Read / Write speeds (`R` / `W`)**.

---

## Display Modes & Inline Drawers

<p align="center">
  <img src="docs/images/modes-comparison.png" alt="Standard View, Super Compact Mode, and Expanded Inline Drawers" width="100%">
</p>

- **Standard View**: Balanced desktop view with GPU, CPU, RAM modules/frequency & DIMM temperatures, and all SSDs.
- **Super Compact Mode (`⊟ / ⊞`)**: One-click minimalist overlay keeping only GPU (`%`, `°C`, `FPS`), CPU (`%`, `°C`), and RAM (`GB`, `%`) — persisted across reboots. For fine-grained control over every section, metric, GPU, and SSD, open **`⚙ → Customize Widget...`**.
- **On-Demand Inline Drawers (`▾`)**: Closed by default so the widget stays sleek and consumes **0% extra CPU/WMI overhead** for process ranking when not expanded.
- **Smart Resource Throttling**:
  - When hidden in the System Tray (with Details closed), polling automatically slows to `≥ 4s` and skips invisible WPF redraws, waking instantaneously when restored.
  - GPU & SMART storage polling skip hidden sections completely when Details is closed, and per-process CPU time queries are skipped when only a GPU or RAM inline drawer is expanded.
  - Drop shadow rendering is isolated on a sibling border layer so WPF never re-blurs dynamic telemetry text on each tick.

---

## Granular Customization, Settings & Per-GPU Processes

<p align="center">
  <img src="docs/images/customization-and-settings.png" alt="SdrogoMonitoring v1.9.2 — Customize Widget, Compact Settings, Binary Delta Updates & Per-GPU Top Processes" width="100%">
</p>

- **Customize Widget (`⚙ → Customize Widget...`)**: Per-component cards (**GPU & FPS**, **CPU**, **RAM**, **SSD / Storage**) letting you toggle whole sections, individual metrics (`Usage %`, `Temperature °C`, `Capacity GB`, `Modules & Speed (MHz)`, `DIMM details`, `Free / Total space`), individual GPUs (dedicated + integrated), individual SSD drives, and the ETW FPS counter + `FPS Exclusions...` dialog.
- **Compact Dark Settings (`⚙ → Settings...`)**: Live opacity slider (`40%–100%`), quick refresh interval pills (`1s`–`5s`), UAC-free **Start with Windows** switch, and **inline update status** (no extra popup when already up to date).
- **Per-GPU Top Processes (DXGI LUID)**: When 2 or more GPUs are enabled, SdrogoMonitoring automatically maps each WDDM counter `luid_0x...` to its physical DXGI adapter and separates Top 5 GPU processes **card-by-card per GPU** with zero extra WMI queries.

---

## Dedicated Details Window (`⚙ → Details, Processes & Charts...`)

<p align="center">
  <img src="docs/images/details-window-live.png" alt="Dedicated Details Window Tab 1 — Power, Sparklines, FPS, Fans & SSD Health" width="100%">
</p>

Open **`⚙ → Details, Processes & Charts...`** for the full 3-tab live analytics window:

### Tab 1 — Power, Cooling & Health (Live)
- **Session Bar**: Tracks active session duration (`hh:mm:ss`) with a 1-click **`↺ Reset Peaks`** button.
- **CPU & GPU KPI Cards**: Live Wattage (`W`), current temperature, session **Min / Max** (plus GPU Hot Spot Max), Clock/VCore/Memory clocks, and smooth **native WPF vector sparklines** (~3-minute rolling history, zero third-party charting dependencies).
- **Auto-Appearing `FPS & FRAMETIME` Card**: Shows up automatically during gameplay with `Live FPS`, `Avg`, `1% low`, `0.1% low`, current frametime (`ms`), and a live frametime stability sparkline.
- **GPU Details, Fans & SSD Health**: Complete VRAM/clock/Hot Spot breakdown per GPU, 2-column live fan speed grid (`RPM / %`), and SMART health + Read/Write/Activity stats for every SSD.

### Tab 2 — Top Processes (GPU / CPU / RAM)
- Full-size live ranking of the top 5 consumers for **GPU** (separated **per active GPU** via DXGI LUID + WDDM 2.0+ utilization `%` & dedicated VRAM — compatible with NVIDIA, AMD, Intel, and Qualcomm Adreno), **CPU** (`TotalProcessorTime` delta), and **RAM** (Working Set).
- Persistent **`Group by app`** toggle (Task Manager-style grouping for multi-process apps like Edge, Chrome, or Discord).
- **Click any process row** to open its executable folder directly in File Explorer.

### Tab 3 — Sensor & Window Diagnostics
- Displays OS & process architecture, Administrator status, **PawnIO** driver status (hidden/not applicable on ARM64), `LibreHardwareMonitor` & ETW FPS status, Windows Startup task status, RAM WMI modules, the **last 20 Window Visibility / TopMost events**, and the complete hardware sensor tree with a 1-click **Copy Report** button.

---

## Top 5 Processes & In-App Auto-Updater

<p align="center">
  <img src="docs/images/top-processes-and-updater.png" alt="Top 5 Processes Tab and In-App GitHub Auto-Updater Flow" width="100%">
</p>

### In-App Auto-Updater (with Binary Delta Patching)
SdrogoMonitoring updates itself directly from this public GitHub Releases repository — **no GitHub account, token, or installer needed**:

1. **Silent Background Check**: Checks `/releases/latest` 8 seconds after launch and every 6 hours (plus manual **`Check now`** inside **`⚙ → Settings...`**). Ignores drafts and prereleases.
2. **Binary Delta Updates (~300–500 KB) + Automatic Full Fallback**: Starting from `v1.9`, when a matching `.delta` patch is available for your current version and architecture (`x64` or `ARM64`), the updater downloads only the ~0.5% binary diff, reconstructs the new `.exe` locally against your read-only executable, and verifies both source and target **SHA-256** hashes. If you skipped versions or anything mismatches, it **seamlessly falls back** to downloading the full portable `.exe`.
3. **Cryptographic & Binary Verification**: Streams the download with live progress, validates the Windows PE (`MZ`) header & minimum size, and verifies the **SHA-256** digest against `SHA256SUMS.txt`.
4. **Atomic Self-Swap**: Replaces the executable in place via an isolated UTF-8 PowerShell script, removes the previous versioned `.exe`, preserves `settings.json`, restarts with `--restarting`, and auto-updates the Windows Startup scheduled task to the new filename.

---

## Hardware Compatibility & System Reliability

- **Adaptive Cross-Hardware Support**:
  - **Desktop x64**: Full sensor coverage via `LibreHardwareMonitorLib 0.9.6`. Uses the signed **[PawnIO](https://pawnio.eu/)** driver (replacing legacy `WinRing0`, which Windows Defender flags) with a built-in 1-click silent installer when CPU temperatures are unavailable.
  - **Laptops & Windows 11 ARM64**: Automatically disables x86 SuperIO/SMBus/PawnIO probing on ARM64 and uses resilient native Windows fallbacks (`GetSystemTimes`, ACPI thermal zones, WDDM 2.0+ GPU counters, `Win32_PhysicalMemory`, `MSFT_StorageReliabilityCounter`).
- **Multi-Monitor, Standby & Gaming Resilience**:
  - Uses direct kernel Win32 `EnumDisplayMonitors` (avoiding stale `Screen.AllScreens` caches) and listens to display, DPI, power/standby, and session unlock (`Win+L`) events.
  - When a primary monitor powers off, the widget temporarily moves to an active screen **without overwriting your saved coordinates**, automatically returning to its exact original spot once the monitor wakes back up.
- **UAC-Free Elevated Startup**:
  - Uses a dedicated Windows Task Scheduler XML bound to your user **SID** (`S-1-5-...`) with `RunLevel=HighestAvailable` (fully compatible with Microsoft Accounts, Windows Hello, and PINs) so the widget starts elevated at logon with zero UAC prompt.

---

## Verify Checksums

Every release ships with a `SHA256SUMS.txt` file. To manually verify a downloaded executable in PowerShell:

```powershell
Get-FileHash .\SdrogoMonitoring-v1.9.2.exe -Algorithm SHA256
```

Compare the output hash against the corresponding line in `SHA256SUMS.txt` from the release page.

---

## Version History

<details>
<summary><strong>Click to expand release changelog (v1.9.2 → v1.0)</strong></summary>

- **v1.9.2**:
  - **RAM Modules & Frequency (`MHz`) in Full View (`⊟`)**: Displays the real cached `Win32_PhysicalMemory` configuration & speed (`Moduli: 2×16 GB • DDR5` + `6000 MHz` badge, zero extra CPU/WMI overhead) above DIMM thermal sensors whenever Full View is enabled, keeping the main RAM line clean without repetition and the `▾` drawer dedicated to Top 5 RAM processes.
  - **Customize Widget Toggle**: Added **`Modules & Speed (MHz)`** (`ShowRamSpeed`, enabled by default, persisted in `settings.json` and included in **↺ Defaults**) inside the RAM customization card (`174/174` xUnit tests).
- **v1.9.1**:
  - **Per-GPU Top 5 Processes & Independent GPU Drawers (`DxgiAdapterResolver`)**: Maps each WDDM counter LUID to its physical DXGI adapter (zero extra WMI queries) so multi-GPU setups show dedicated Top 5 process lists **per active GPU** in Tab 2 (*Top Processes*) and give each GPU in the widget its own **independent `▾` drawer** with its own hardware details and Top 5 processes.
  - **Inline Update Status in Settings**: Clicking **Check now** in **Settings** reports checking / already up-to-date / errors directly inside the Updates card without spawning an extra dialog.
  - **Resource Optimizations**: Skips GPU hardware polling completely when the GPU section is hidden (and Details closed), skips per-process CPU time queries when only the GPU or RAM inline drawer is expanded, caches DXGI adapter LUIDs & WMI scope, and reuses process sampling buffers to cut GC allocations (`168/168` xUnit tests).
- **v1.9**:
  - **Redesigned `⚙` Menu & No Widget Right-Click Menu**: Clicking `⚙` opens a clean 4-item dark dropdown (**Details, Processes & Charts...**, **Customize Widget...**, **Settings...**, **Exit**) while keeping all 5 quick header controls (`⊟`, `📌`, `🔓`, `⚙`, `—`).
  - **Granular Widget Customization (`CustomizeWidgetWindow`)**: Per-component cards (**GPU & FPS**, **CPU**, **RAM**, **SSD / Storage**) with section toggles, per-metric checklists (`Usage %`, `Temperature °C`, `Capacity GB`, `DIMM details`, `Free/Total space`), individual GPU & SSD checkboxes, **Show FPS (ETW)** toggle + **FPS Exclusions...** shortcut, and **↺ Defaults**.
  - **Compact Dark Settings Dialog (`SettingsWindow`)**: Live opacity slider (`40%–100%`), refresh interval pill buttons (`1s–5s`), async **Start with Windows** toggle switch, and **Updates** status & check card.
  - **Binary Delta Auto-Updater (`BinaryDeltaPatcher`)**: Zero-dependency `SDGD1 + GZip` patcher reducing future updates from ~76 MB to ~300–500 KB with bit-for-bit source & target SHA-256 verification and silent fallback to the full `.exe`.
  - **Static WPF Safety Test Suite (`WpfStaticSafetyTests`)**: Expanded automated test suite to 167 tests covering WPF constructor initialization safety, numeric format strings, XAML resources/handlers, and binary delta patching.
- **v1.8.5**: Hotfix for a crash when opening the `⚙` Details window (`NullReferenceException` triggered during XAML `InitializeComponent` before callback initialization), hardened dialog openers, and added automatic crash logging (`%LocalAppData%\SdrogoMonitoring\crash.log`).
- **v1.8.4**: Windows theme-adaptive update dialog (`UpdatePromptWindow`, auto-switching between Dark and Light mode including native DWM titlebar) with clean plain-text changelog formatting, fixed header layout when an update badge is shown (replaces version pill + extra breathing room), and fixed `:0.0` decimal formatting for update size (`76.3 MB`) and RAM process tooltips.
- **v1.8.3**: Automatic dedicated-only GPU filtering when 2+ GPUs are detected (hiding the integrated GPU while always keeping the single available GPU on single-GPU / laptop / ARM64 systems) + Dark **`FPS Exclusions...`** dialog with manual input and a searchable picker of recently FPS-detected & running apps, persisted in `settings.json`.
- **v1.8.2**: In-app GitHub Releases auto-updater (`x64`/`ARM64` auto-selection, streaming progress bar, PE + `SHA256SUMS.txt` integrity check, atomic swap + auto-restart, update badge `↑ vX.Y`).
- **v1.8.1**: Major performance & rendering optimization (`SamplingCadencePolicy`, 4 MB Informational ETW session with dynamic start/stop, lazy WMI, 4s tray-hidden polling, separated `DropShadowEffect` layer).
- **v1.8**: Rebrand to **SdrogoMonitoring**, version badge in header, and on-demand **Top 5 Processes (GPU / CPU / RAM)** in inline drawers and Tab 2 with `Group by app`.
- **v1.7.5**: Kernel `EnumDisplayMonitors` multi-monitor tracking, independent 2s visibility/TopMost watchdog, `Win+L` session recovery, and live Window Visibility diagnostic log.
- **v1.7.4**: Improved Always-on-Top persistence during full-screen/borderless gaming.
- **v1.7.3**: Stability audit, automated xUnit test suite, non-blocking async UI, 2s WMI timeouts, and monitor power-off coordinate preservation.
- **v1.7 – v1.7.2**: **Super Compact Mode (`⊟/⊞`)**, plus unified ETW FPS filtering excluding Wallpaper Engine, `msedgewebview2`, browsers, chat/music apps, and game launchers.
- **v1.6 – v1.6.1**: Full **Windows 11 ARM64** & laptop adaptive telemetry (`NativeWindowsTelemetry`), native `win-arm64` builds, SID-based Task Scheduler startup, and versioned executable naming.
- **v1.5**: Native WPF Dark Mode context menu & tray menu, session `Min / Max` peaks, native WPF sparklines, and live `FPS & Frametime` card (`Avg`, `1% low`, `0.1% low`).
- **v1.3 – v1.4**: Anti-cheat safe ETW FPS badge (`TraceEvent`) and 1-click signed **PawnIO** auto-installer with Windows 11 DriverStore detection.
- **v1.0 – v1.2**: Initial dark glassmorphism widget (GPU, CPU, physical RAM + DIMM temps, SSD drives with File Explorer-style free space, expandable drawers, and Details window).

</details>
