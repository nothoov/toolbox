# Changelog

## 0.3.2 — 2026-12-24

- **Gaming Network Diagnostics.** Open **MW4 Network Test → Gaming Network Diagnostics** to check your connection, router discovery and local port status. The optional bufferbloat test compares delay at idle, during a download and during an upload. Pause games and streams first. **The test can transfer several GB.** It now explains when there is too little data for a reliable result.
- **MW4 match tools.** Choose your launcher, import a screenshot or record a one- or five-minute session. Compare runs on the same route and review latency, loss, FPS and input delay when available. Frame timing is optional. Review supported network adapter changes separately and restore saved settings.
- **App Updater.** Scan for eligible WinGet updates, exclude apps and review the versions before you install. Installers run one at a time. Toolbox checks the result before moving on.
- **Personal Settings and Debloat.** Answer three questions about Windows Search, VALORANT and Xbox or Game Pass. Review the plan and verify a new restore point before applying it. Xbox exclusions carry through to optional cleanup and app removal. Review exact app names and Windows AI settings separately.
- **35 Individual Tweaks.** Search by name or category, inspect commands and try the new Quantum scheduler option. Undo and Restore saved original keep separate backups. Individual Tweaks does not create a restore point automatically.
- **Windows Repair and PC Health.** Run diagnostics before deciding on advanced repairs. Toolbox checks for signs of a modified Windows installation and prevents overlapping repairs. Retry a failed health report without leaving the page.
- **GPU Studio and Windows Settings.** Apply the updated NVIDIA profile independently of a driver install. Explorer readings and Widgets availability now reflect more of your current setup. Recovery prompts and five additional languages have also been updated.

## 0.3.1 — 2026-12-12

- **Grouped sidebar and Home.** Pin and reorder your favorite tools, see recent changes and compare short CPU runs. Use **Ctrl+K** to find tools, settings and tweaks. In a smaller window, open the sidebar with the button at the top left.
- **Automatic restore points.** Toolbox requests a Windows restore point before supported system changes. If Windows cannot verify a new point, you can cancel, retry or continue once without one. This starts enabled. Open **Change history → Restore points** to manage it or create a point manually. Keep separate backups of personal files.
- **Hardware trends.** Open **Home** or **PC Health** to review up to 30 days of CPU, GPU, memory and system drive readings. Temperatures appear when sensors are active. Sampling runs while Toolbox is open and idle. You can pause, export a CSV or clear the local history.
- **Windows Settings and Change history.** Review changes together, save or import profiles and restore supported settings. History checks the current value before offering recovery.
- **Startup Manager and Windows Repair.** See publisher details and recent slow launches when Windows supplies them. Repair time estimates use observed progress and successful runs on your PC.
- **Gaming and maintenance.** Review COD tuning suggestions and compare local config files, compare driver versions in GPU Studio, see ISLC thresholds relative to installed memory and review cleanup sizes by category. MW4 Network Test adds estimated jitter and gaps between readings.
- **Preferences and updates.** Toolbox remembers window placement, adds compact spacing and startup animation controls, and checks for updates in the background. Spanish, Portuguese, French, German and Arabic translations have expanded.

## 0.2.1 — 2026-12-12

- **Windows Settings** now has 47 controls, including a master desktop icon switch, five individual icon controls, and shortcut arrows. Rows show live or saved state and explain when an option depends on your Windows build, hardware, or policy.
- **Individual Tweaks** adds 33 entries with registry and action previews, Apply, Reset to Windows defaults, and Undo.
- **Startup Manager** shows app and task status and can enable or disable eligible entries. **Home** adds Windows security status, the active power plan, uptime, drive usage, and a Task Manager shortcut.
- **MW4 Network Test** records server latency and packet loss on-device. It supports manual readings, charts, and comparisons between saved runs.
- **Windows Repair** shows the DISM and SFC commands in the order they run. **Cleanup** shows why temporary files were kept when Windows supplies details.

## 0.2.0 — 2026-12-11

- Updated the toolbox with the original nH logo and a graphite, copper, blue, and cyan theme. Tool tabs wrap in smaller windows.
- Added Home with hardware details and shortcuts.
- Added Windows Settings for pointer precision, file name extensions, hidden files, and desktop icon visibility. Settings refresh when the toolbox regains focus.
- Added Startup Manager to review startup apps and scheduled tasks and open the Windows tools that manage them.
- Added read-only registry and PowerShell previews for individual tweaks and a source preview for the DISM + SFC full repair.

## 0.1.9 — 2026-11-26

- Improved text contrast in progress and confirmation dialogs, including the Close button, status labels and Xbox component choices.

## 0.1.8 — 2026-11-25

- Removed irrelevant legacy FiveM preset notices from successful GPU and NVIDIA profile completion.
- The old machine-specific entries remain excluded. Actionable warnings and errors stay visible; driver installation and profile settings are unchanged.

## 0.1.7 — 2026-11-25

- Fixed a `Microsoft.PowerShell.Utility` module error that could stop the adaptive NVIDIA profile step near 90% in Auto GPU.
- Profile file checks now work in the packaged toolbox host without depending on that PowerShell module. Existing settings, snapshots, verification and rollback behavior are retained.
- If the driver installation already completed before this error, update the toolbox and run **Apply NVIDIA Profile** in GPU Studio; reinstalling the driver is unnecessary.

## 0.1.6 — 2026-11-24

- NVIDIA profile preparation now uses the installed driver's current game profiles and applies the toolbox's existing supported custom settings.
- Retained explicit custom profiles, settings and added game associations, with toolbox values taking precedence on conflicts. Refreshing driver defaults can restore previously deleted vendor profiles or associations. Unsupported or unmatched entries are reported.
- Added a before-change snapshot and export of the resulting profiles using the actual installed driver version.
- Updated NVIDIA profile descriptions and confirmation text in all supported interface languages.

## 0.1.5 — 2026-11-24

- Added automatic discovery of compatible NVIDIA WHQL Game Ready drivers, including 621.40. Future compatible releases can appear without a toolbox update.
- New driver entries use the existing NVCleanstall debloat, component selection and clean-install workflow.
- Retained existing compatible driver choices and a saved catalog when NVIDIA's live lookup is unavailable.
- Driver selection and installation remain explicit actions. Driver downloads are checked before the existing installation workflow continues.
- Fixed a progress-counter overflow that could stop preparation of large driver packages.

## 0.1.4 — 2026-11-14

- Added the optional nothoov Matte Chalk cursor pack in Personal Settings.
- Added separate Apply and Restore controls for the cursor pack.
- Retained the existing startup presentation and update confirmation.

## 0.1.3 — 2026-11-14

- Added a monochrome sci-fi startup sequence with a segmented loading bar, animated rings and an nH logo reveal over a subtle galaxy backdrop.
- Improved startup text contrast and readability.
- Removed unnecessary access notices from the interface.

## 0.1.2 — 2026-11-14

- Startup now asks whether to install a newer release instead of only showing a notice after the splash.
- The update confirmation appears above the splash screen. Declining keeps the current version open; no update downloads without approval.
- Added a startup integration check that exercises the packaged app, its gateway and the live GitHub feed together.
- Retained title-bar dragging, the administrator launch fix, package verification and update recovery.

## 0.1.1 — 2026-11-14

### Fixed

- Drag the toolbox using the logo, title or empty header space. Dragging a maximized window restores it so it can be moved.
- Navigation, update and window-control buttons remain clickable without starting a drag.
- Corrected the launcher handoff across administrator approval, which could reject a valid downloaded copy with an Ownership Protection message.

### Retained

- Package signatures, file-integrity checks and protected launch validation.
- GitHub update checks, confirmation before installing an update and recovery of the previous executable if installation fails.
- The white nH logo and existing startup presentation.

## 0.1 — 2026-11-14

- Initial nothoovs-toolbox release with Overview, Windows Repair, GPU Studio, COD Config, Debloat, ISLC Setup, PC Health and Cleanup.
- Added GitHub release updates and Discord support links.
