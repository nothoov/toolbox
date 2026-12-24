<h1 align="center">nothoovs-toolbox</h1>

<p align="center">Monitor your PC, tune Windows and track latency and packet loss in Call of Duty.</p>

<p align="center">
  <a href="https://github.com/nothoov/toolbox/releases/latest/download/nothoovs-toolbox.exe"><img src="docs/images/download.png" width="263" alt="Download nothoovs-toolbox.exe for Windows"></a>
</p>

<p align="center">
  <a href="#screenshots">Screenshots</a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Changelog</a> &nbsp;·&nbsp;
  <a href="https://www.discord.gg/89YeTh3zgB">Discord</a>
</p>

[![Home dashboard with pinned tools, recent activity, hardware usage and Windows status](docs/images/home.png)](docs/images/home.png)

## Get started

1. Download **`nothoovs-toolbox.exe`** from the [latest release](https://github.com/nothoov/toolbox/releases/latest). You only need the EXE.
2. Open it on Windows and approve the administrator prompt. No license key is required.
3. Press <kbd>Ctrl</kbd> + <kbd>K</kbd> and search for **file name extensions**. Select the result to see the current setting before changing it.

**Already using Toolbox?** It checks for updates when you open it. Select **Check for updates** and confirm to install. Toolbox verifies the download, restarts and keeps the previous EXE for recovery.

## Screenshots

Select any image to view it at full size. The v0.3.2 screenshots use sample data.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="docs/images/mw4-network-test.png"><img src="docs/images/mw4-network-test.png" alt="MW4 match results with a server latency spike and three bursts of packet loss"></a>
      <br><strong>MW4 Network Test</strong><br>
      See when latency spikes and packet loss overlap during a match.
    </td>
    <td width="50%" valign="top">
      <a href="docs/images/gaming-network-diagnostics.png"><img src="docs/images/gaming-network-diagnostics.png" alt="Gaming Network Diagnostics measuring 24 ms at idle, 44 ms while downloading and 31 ms while uploading"></a>
      <br><strong>Gaming Network Diagnostics</strong><br>
      Measure how much delay downloads and uploads add.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="docs/images/windows-settings.png"><img src="docs/images/windows-settings.png" alt="Two File Explorer settings queued for review alongside their current values"></a>
      <br><strong>Windows Settings</strong><br>
      Search 47 controls, review pending changes together and save a profile.
    </td>
    <td width="50%" valign="top">
      <a href="docs/images/individual-tweaks.png"><img src="docs/images/individual-tweaks.png" alt="Background game recording tweak showing current, proposed and default registry values"></a>
      <br><strong>Individual Tweaks</strong><br>
      Preview the commands and registry values for 35 tweaks.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="docs/images/hardware-trends.png"><img src="docs/images/hardware-trends.png" alt="Hardware trends chart with CPU usage, average and peak over 24 hours"></a>
      <br><strong>Hardware trends</strong><br>
      Chart up to 30 days of CPU, GPU, memory and drive usage.
    </td>
    <td width="50%" valign="top">
      <a href="docs/images/gpu-studio.png"><img src="docs/images/gpu-studio.png" alt="GPU Studio showing the installed NVIDIA driver, a saved rollback version and profile actions"></a>
      <br><strong>GPU Studio</strong><br>
      Compare NVIDIA drivers, apply profiles or roll back to a saved driver.
    </td>
  </tr>
</table>

## Before you make changes

Toolbox requests a restore point by default before supported changes. Open **Change history → Restore points** to manage this or create one yourself. Back up important files separately before removing apps or running Cleanup.

- **Optimization Suite → Personal Settings** asks about Windows Search, VALORANT and Xbox or Game Pass. Toolbox verifies a new restore point before applying the plan. Debloat and Cleanup are separate choices.
- **Individual Tweaks** saves registry values and skips automatic restore points. **Undo** reverses the last change. **Restore saved original** returns to the first saved value when available.

## Common questions

<details>
<summary><strong>How do I customize Home?</strong></summary>

Select **Manage pins** on Home to choose and reorder tools. In a small window, use the button at the top left to open the sidebar. **Toolbox preferences** includes compact spacing, reduced motion and an option to skip the startup animation.

</details>

<details>
<summary><strong>Which network test should I run?</strong></summary>

For in-game readings, enable **Server Latency** and **Packet Loss** in Call of Duty under **Settings → Interface → Telemetry**. Join a match, choose **MW4 Network Test → Start test**, then switch back to the game.

If lag shows up when someone downloads or uploads, open **MW4 Network Test → Gaming Network Diagnostics**. Pause games and streams before selecting **Bufferbloat test**. It starts immediately and **can use several GB of data**. In the screenshot above, the connection took 24 ms to respond at idle and 44 ms while downloading. That is 20 ms of added delay.

</details>

<details>
<summary><strong>Which tools can help with Windows maintenance?</strong></summary>

- **Startup Manager** lists startup apps and scheduled tasks. Windows may also provide publisher details and slow launch times.
- **Windows Repair** lets you run diagnostic checks before deciding whether to use DISM or SFC.
- **App Updater** scans for eligible WinGet updates. Choose which apps to update and review the versions before installing.

</details>

<details>
<summary><strong>Where are my hardware readings stored?</strong></summary>

**Home → Hardware trends** records readings locally every 30 seconds while Toolbox is open and idle. Gaps indicate missing readings. You can pause recording, export the history or clear it. Temperature readings require active PC Health sensors.

</details>

<details>
<summary><strong>Do I need to reinstall my NVIDIA driver to apply a profile?</strong></summary>

On a supported NVIDIA GPU, open **GPU Studio → Apply NVIDIA Profile Inspector Profile** to use your installed driver. If a driver install finished but the profile step failed, you can retry the profile on its own.

</details>

## Support

[Get help on Discord](https://www.discord.gg/89YeTh3zgB). Include your Toolbox and Windows versions, the page you were using and the exact error message. Remove personal details from screenshots and logs before sharing them.

This repository hosts downloads and documentation. The application source is private.

