# Velkor (Early Release)

> **Early Release Notice:** Velkor is currently in early release (`v0.1.0`). Features and hardware coverage are actively being refined based on feedback.

Velkor is a lightweight, instrument-grade Windows desktop application for monitoring and controlling your PC from one place — built for low background CPU and memory usage.

## Features

- **Overview:** Single-screen live summary of CPU, RAM, GPU, disk, network, temperatures, top processes, drive capacity, battery status, uptime, and real-time threshold alerts.
- **Performance:** Dedicated full-width views for CPU (including per-core load and live clocks), Memory, GPU, Disk, Network, and Hardware Sensors with 60-second sparklines.
- **Task Manager (Processes, Startup, Services):** Virtualised process list with search, sorting, parent-child tree and app grouping, priority and CPU affinity controls, protected system-process safeguards, startup item management, and Windows service controls.
- **Storage:** Volume overview, SMART / drive health verdicts, multi-threaded folder treemap analyzer, and safe cache/duplicate/old-download cleaner (deletes to the Recycle Bin by default and previews every item before deletion).
- **Controls:** Per-display brightness (laptop internal panel + DDC/CI external monitors), master and per-application Windows audio mixer, microphone controls, power plan switcher, and confirmed Lock / Sleep / Restart / Shut down actions.
- **System:** Deep hardware specifications (device model, CPU caches and features, motherboard/BIOS, per-slot RAM, GPU driver details, storage, displays, network, OS, battery) with TXT/JSON export, plus native Battery, System, and Disk health reports.
- **Usage (Digital Wellbeing):** Lightweight local-only foreground screen-time tracker with daily totals, hourly heatmap, 7-day and 30-day trends, and optional per-app daily limits.
- **Performance Overlay:** Customizable, click-through always-on-top HUD with selectable and reorderable metrics, per-monitor positioning, global toggle hotkey (`Ctrl+Shift+F10`), and passive ETW FPS + 1% low tracking.
- **Power Efficiency:** Visibility-driven telemetry sampling, Power Mode presets (`Balanced`, `Saver`, `Performance`), automatic WebView2 suspension when minimised, and near-zero background footprint when hidden to the system tray.

## Requirements

- **Operating System:** Windows 10 or Windows 11 (64-bit / x64).
- **WebView2 Runtime:** Microsoft Edge WebView2 Runtime (already pre-installed on Windows 11 and most updated Windows 10 systems). If WebView2 is missing on your machine, the installer automatically downloads and runs Microsoft's official Evergreen WebView2 bootstrapper during installation — that case requires an internet connection.

## Why Administrator Rights Are Needed

Velkor requests Windows administrator elevation (UAC) at launch so it can access Windows interfaces that are restricted for standard users:
- Hardware temperature, fan, and storage health sensors (WMI / storage APIs)
- Passive ETW frame-rate (FPS) monitoring for the performance overlay
- Managing system processes, priorities, CPU affinity, and Windows services

If you decline the UAC prompt, Velkor continues in limited mode and marks restricted sensors as `N/A (needs admin)`. You can re-enable or change launch elevation behaviour anytime in **Settings**.

## Privacy

Velkor runs locally on your computer. Usage history, reports, and settings are stored locally in your Windows user profile (`%APPDATA%\com.velkor.app`) and can be cleared inside the app. **Velkor does not collect or transmit personal data.**

## Install & Uninstall

### Install
1. Download the latest official installer (`Velkor_0.1.0_x64-setup.exe`) from the [Releases page](https://github.com/starboy9917/velkor/releases).
2. Run the installer, review the licence agreement, and follow the prompts.

### Uninstall
1. Open **Windows Settings > Apps > Installed apps**, find **Velkor**, and click **Uninstall**.
2. The uninstaller removes the application and its Start-with-Windows entry.
3. To also remove your local settings, usage history, and saved reports, check **"Also delete my Velkor data"** during uninstall.

## Known Limitations

- **FPS counter:** Requires administrator privileges and tracks windowed or borderless fullscreen games/apps passively via Windows ETW Present events (no DLL injection or game hooks). When no eligible app is presenting frames, it displays `N/A (no active game/app)`.
- **Hardware sensor availability:** Not every laptop or motherboard exposes all temperature, fan speed, power draw, or SMART attributes to Windows. Velkor never fakes or estimates missing values; unavailable sensors display `N/A (not exposed by hardware)`.
- **Windows SmartScreen warning (unsigned installer):** Because this early release installer is not yet code-signed, Windows Defender SmartScreen may display a *"Windows protected your PC"* / *"Unknown publisher"* dialog when running the installer. To proceed with an official download from the Releases page:
  1. Click **More info**.
  2. Click **Run anyway**.

## Support

- **Bug reports & feedback:** Open an issue on [GitHub Issues](https://github.com/starboy9917/velkor/issues).
- **Direct contact:** `dhairyajethas@gmail.com`

## Licence

Velkor is proprietary freeware (not open source). See [LICENSE](LICENSE.txt) for the full End-User Freeware Licence Agreement, and `THIRD-PARTY-NOTICES.txt` (installed alongside `velkor.exe` and viewable in **Settings > About**) for third-party software and font notices.

## Screenshots

![Velkor screenshot 1](screenshots/screenshot-1.png)

![Velkor screenshot 2](screenshots/screenshot-2.png)

![Velkor screenshot 3](screenshots/screenshot-3.png)

![Velkor screenshot 4](screenshots/screenshot-4.png)

![Velkor screenshot 5](screenshots/screenshot-5.png)

![Velkor screenshot 6](screenshots/screenshot-6.png)

![Velkor screenshot 7](screenshots/screenshot-7.png)

