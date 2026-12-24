# nothoovs-toolbox

A Windows desktop toolbox for system information, maintenance, repair and configuration. Version **0.3.2** adds Gaming Network Diagnostics, App Updater and a reviewed Personal Settings plan. Press **Ctrl+K** to find a tool or setting.

[Download the latest release](https://github.com/nothoov/toolbox/releases/latest) · [Changelog](CHANGELOG.md) · [Discord support](https://www.discord.gg/89YeTh3zgB)

## What's inside

| Page | Features |
| --- | --- |
| **Home** | Pinned tools, recent changes, hardware trends, CPU comparisons, security status, drive usage, power plan and uptime. |
| **Change history** | Review recent changes, recover supported settings and manage Windows restore points. |
| **Optimization Suite** | Personal settings, services, registry controls and VALORANT compatibility checks. Individual Tweaks groups 35 entries by category with source previews, Apply, Reset, Undo and Restore saved original. |
| **Windows Settings** | Review changes together, save profiles and choose from 47 controls, including the master desktop icons switch and five individual icons. Availability depends on Windows, policy and hardware. |
| **Startup Manager** | Search startup apps and scheduled tasks, see available publisher and slow-launch details and manage eligible items inline. |
| **MW4 Network Test** | Record timed sessions, import screenshots, compare matching routes and measure delay under download and upload load. The optional bufferbloat test can transfer several GB. |
| **Windows Repair** | Run diagnostic checks, then review DISM and SFC repairs separately or together. Recovery shortcuts and progress appear alongside the checks. |
| **GPU Studio** | Automatic discovery of compatible NVIDIA WHQL Game Ready drivers, driver version comparison, driver debloating, clean-install workflow and profile settings that use the installed driver's current game profiles. |
| **COD Config** | Install and restore supported Call of Duty configurations, with tuning suggestions, backup status and local file comparison. |
| **Debloat** | Review exact app names before removing selected packages. Windows AI settings have a separate review. |
| **ISLC Setup** | Configure Intelligent Standby List Cleaner for detected memory, manage startup and control its running state. |
| **PC Health** | Hardware graphs, CSV export and on-demand Windows health and reliability reports. |
| **App Updater** | Scan eligible WinGet upgrades, exclude apps and review the selected versions before installation. |
| **Cleanup** | Scan supported cleanup locations, review estimated space and select what to clean. |

## Getting started

1. Download **`nothoovs-toolbox.exe`** from the [latest release](https://github.com/nothoov/toolbox/releases/latest).
2. Save it in a folder you can keep and open it on Windows. Approve the administrator prompt for system tools.
3. Choose a page and review the action before applying changes. Keep the app open while an operation is running.

**Change history → Restore points** controls automatic restore points. This starts enabled. Before supported system changes, Toolbox asks Windows to create a point. If a new point cannot be verified, you can cancel, retry or continue once without one. Personal Settings always requires a newly verified point. Individual Tweaks has its own backups and skips automatic restore points. Keep separate backups of personal files.

**Home → Hardware trends** shows CPU, GPU, memory and system drive readings. Toolbox samples every 30 seconds while open and idle. Temperatures require active sensors. Up to 30 days of readings stay on this PC. Use the graph controls to pause, export or clear them.

To use the included cursor pack, open **Optimization Suite → Personal Settings → nothoovs-toolbox Matte Chalk cursors** and choose **Install & apply**. **Restore previous** returns to your saved cursor scheme.

GPU Studio checks NVIDIA for Game Ready releases matched to your detected GPU and Windows version, so newly released compatible drivers can appear without a toolbox update. New entries use the same driver debloat and clean-install steps as the existing choices. You still choose the driver and confirm the operation. Discovery does not install anything. If the live lookup is unavailable, the toolbox can use recent saved NVIDIA entries alongside NVCleanstall's compatible driver list. A download still requires internet access unless the package is already cached.

The NVIDIA profile step uses game profiles supplied by your installed driver and applies the toolbox's supported custom settings. Explicit custom profiles, settings and added game associations are retained. Toolbox values take precedence when both specify the same setting. Refreshing driver defaults can restore vendor profiles or associations you previously deleted. Unsupported or unmatched entries are reported. A snapshot is saved before changes, and the resulting profile export reflects the actual installed driver version. New game profiles come from NVIDIA's driver. The toolbox keeps its existing tuning values.

If Auto GPU already installed your driver but stopped at the profile step with a `Microsoft.PowerShell.Utility` error, update the toolbox and use **Apply NVIDIA Profile** in GPU Studio. You do not need to reinstall the driver to retry that step.

The standalone executable is the file to share. GPU Studio's NVIDIA controls require compatible NVIDIA hardware. Other features depend on the software and hardware installed on the PC. Internet access is needed for update checks and tools that download components.

## Updates

Toolbox checks for new releases in the background. Select **Check for updates** to review an available update and confirm installation. The updater verifies the download and keeps the previous executable for recovery.

On older builds, select **Check for updates** and confirm **v0.3.2** when offered. Your executable keeps its filename during the update.

## Support

Join [Discord](https://www.discord.gg/89YeTh3zgB) for help or feedback. When reporting a problem, include the app version, Windows version, affected page and exact error message. Include a relevant log if available, after removing personal information.

This repository hosts product information and executable releases. Development source is maintained privately.
