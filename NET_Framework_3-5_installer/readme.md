# .NET Framework 3.5 Offline Installer

An automated Windows Batch (`.cmd`) script to install **.NET Framework 3.5** (`NetFx3`) offline from a **Windows 10** or **Windows 11** `.iso` image using `DISM`, complete with a GUI file picker, automatic error recovery, and diagnostic logging.

## Features

* **Automatic Admin Elevation:** Automatically requests Administrator privileges via PowerShell if not already running elevated.
* **Pre-Flight Checks:**
  * Checks if `.NET Framework 3.5` is already enabled before mounting or running `DISM`.
  * Configures and starts `TrustedInstaller` (`wuauserv` / `trustedinstaller` recovery supported).
* **GUI ISO File Selector:** Opens a standard Windows file dialog (`OpenFileDialog`) to browse and select a Windows 10 or Windows 11 `.iso` file.
* **Safe ISO Mounting & Unmounting:** Dismounts any stale mount for the chosen `.iso`, mounts the image, locates `<Drive>:\sources\sxs`, verifies `.NET 3.5` `.cab` availability, and automatically unmounts the `.iso` on exit.
* **Automatic Error Handler & Retry Loop:**
  * Retries installation up to **2 attempts**.
  * Restarts `wuauserv` and `TrustedInstaller` services.
  * Runs `DISM /Online /Cleanup-Image /RestoreHealth` using `install.wim` or `install.esd` from the mounted ISO (or standard health check if neither is present).
* **Diagnostic Logging:** Writes logs to `%TEMP%\NetFx35_Installer.log` and offers to open the log in Notepad if auto-recovery cannot resolve an error.

## Requirements

* **OS:** **[Windows 10 or Windows 11](https://www.microsoft.com/en-us/software-download/)** (with `.iso` mounting support via PowerShell `Mount-DiskImage`).
* **Source:** A valid Windows 10 or Windows 11 installation `.iso` containing `sources\sxs` with the `.NET Framework 3.5` package.
* **Privileges:** Administrator rights (prompted automatically).

## Usage

1. Save the script below as `NET_Framework_3-5_installer.cmd`.
2. Double-click `NET_Framework_3-5_installer.cmd` and approve the **UAC** prompt.
3. Select your Windows 10 or Windows 11 `.iso` file in the file picker window.
4. Wait for `DISM` to finish installing `.NET Framework 3.5` and unmounting the ISO.

## Common Exit Codes & Troubleshooting

| Exit Code | Hex / Meaning | Cause & Resolution |
| :--- | :--- | :--- |
| `0` | Success | `.NET Framework 3.5` installed cleanly. |
| `3010` | Reboot Required | Installation succeeded; restart Windows to complete setup. |
| `-2146498529` | `0x800f081f` | Source files not found or ISO build/edition does not match the installed OS. |
| `-2146498270` | `0x800f0922` | Pending Windows Update reboot or insufficient System Reserved partition space. |
| `-2146498298` | `0x800f0906` | Source files could not be read/downloaded. |
| `50` | `ERROR_NOT_SUPPORTED` | Feature not supported/applicable or a restart is needed first. |
| `740` | `ERROR_ELEVATION_REQUIRED` | Missing Administrator privileges. |

## Log File Location

Diagnostic logs are written to `%TEMP%\NetFx35_Installer.log`.
