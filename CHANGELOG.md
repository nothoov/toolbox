# Changelog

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
