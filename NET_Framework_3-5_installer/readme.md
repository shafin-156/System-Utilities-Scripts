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

* **OS:** Windows 10 or Windows 11 (with `.iso` mounting support via PowerShell `Mount-DiskImage`).
* **Source:** A valid Windows 10 or Windows 11 installation `.iso` containing `sources\sxs` with the `.NET Framework 3.5` package.
* **Privileges:** Administrator rights (prompted automatically).

## Usage

1. Save the script below as `NET_Framework_3-5_installation.cmd`.
2. Double-click `NET_Framework_3-5_installation.cmd` and approve the **UAC** prompt.
3. Select your Windows 10 or Windows 11 `.iso` file in the file picker window.
4. Wait for `DISM` to finish installing `.NET Framework 3.5` and unmounting the ISO.

## Script (`NET_Framework_3-5_installation.cmd`)

```bat
@echo off
setlocal EnableExtensions EnableDelayedExpansion
title .NET Framework 3.5 Offline Installer

set "CREATOR_NAME=Shafin"
set "GITHUB_LINK=[https://github.com/shafin-156](https://github.com/shafin-156)"

set "LOG_FILE=%TEMP%\NetFx35_Installer.log"
set "ISO_PATH="
set "MOUNT_LETTER="
set "DISM_EXIT=1"
set "RETRY_COUNT=0"

net session >nul 2>&1
if %errorlevel% neq 0 (
    echo Requesting Administrator privileges...
    powershell -NoProfile -ExecutionPolicy Bypass -Command "Start-Process -FilePath '%~f0' -Verb RunAs"
    exit /b
)

cls
echo ============================================================================
echo         .NET FRAMEWORK 3.5 INSTALLER
echo ============================================================================
echo   Creator : %CREATOR_NAME%
echo   GitHub  : %GITHUB_LINK%
echo ============================================================================
echo.

> "%LOG_FILE%" echo [%DATE% %TIME%] Starting .NET Framework 3.5 Offline Installer

echo [*] Checking current .NET Framework 3.5 status...
Dism /Online /Get-FeatureInfo /FeatureName:NetFx3 | findstr /C:"State : Enabled" >nul 2>&1
if %errorlevel% equ 0 (
    echo [OK] .NET Framework 3.5 is ALREADY installed and enabled on this PC!
    >> "%LOG_FILE%" echo [INFO] NetFx3 already enabled. Exiting.
    pause
    exit /b 0
)

echo [*] Ensuring Windows Modules Installer service is ready...
sc config trustedinstaller start= demand >nul 2>&1
net start trustedinstaller >nul 2>&1

echo [*] Waiting for ISO selection...
for /f "usebackq delims=" %%I in (`powershell -NoProfile -STA -Command "Add-Type -AssemblyName System.Windows.Forms; $dlg = New-Object System.Windows.Forms.OpenFileDialog; $dlg.Title = 'Select Windows 10 or Windows 11 ISO';$dlg.Filter = 'ISO Image (*.iso)|*.iso|All Files (*.*)|*.*'; if ($dlg.ShowDialog() -eq [System.Windows.Forms.DialogResult]::OK) { [Console]::OutputEncoding = [System.Text.Encoding]::UTF8; Write-Output$dlg.FileName }"`) do (
    set "ISO_PATH=%%I"
)

if not defined ISO_PATH (
    echo [!] No ISO file selected. Exiting...
    >> "%LOG_FILE%" echo [WARN] User cancelled file selection.
    timeout /t 2 >nul
    exit /b 1
)

if not exist "%ISO_PATH%" (
    echo [X] Error: Selected file not found: "%ISO_PATH%"
    >> "%LOG_FILE%" echo [ERROR] File not found: "%ISO_PATH%"
    pause
    exit /b 1
)

echo [+] Selected ISO : "%ISO_PATH%"
>> "%LOG_FILE%" echo [INFO] Selected ISO: "%ISO_PATH%"

echo [*] Mounting ISO image...
powershell -NoProfile -ExecutionPolicy Bypass -Command "Dismount-DiskImage -ImagePath '%ISO_PATH%' -ErrorAction SilentlyContinue | Out-Null"

for /f "usebackq delims=" %%D in (`powershell -NoProfile -ExecutionPolicy Bypass -Command "try { $img = Mount-DiskImage -ImagePath '%ISO_PATH%' -PassThru -ErrorAction Stop; Start-Sleep -Seconds 2; $vol = Get-DiskImage -ImagePath '\%ISO_PATH\%' \vert{} Get-Volume; Write-Output$vol.DriveLetter } catch { exit 1 }"`) do (
    set "MOUNT_LETTER=%%D"
)

for /f "tokens=* delims= " %%A in ("!MOUNT_LETTER!") do set "MOUNT_LETTER=%%A"

if not defined MOUNT_LETTER (
    echo [X] Error: Failed to mount ISO. The file may be corrupted or in use.
    >> "%LOG_FILE%" echo [ERROR] Mount-DiskImage failed for "%ISO_PATH%"
    pause
    exit /b 1
)

set "SXS_PATH=!MOUNT_LETTER!:\sources\sxs"
echo [+] Mounted at   : !MOUNT_LETTER!:\
echo [+] SxS Source   : !SXS_PATH!

if not exist "!SXS_PATH!\*netfx3*.cab" (
    echo [X] Error: .NET 3.5 CAB package not found in "!SXS_PATH!".
    echo     Ensure you selected an official Windows 10 or Windows 11 ISO matching your OS.
    >> "%LOG_FILE%" echo [ERROR] Missing netfx3 cab in !SXS_PATH!
    set "DISM_EXIT=2"
    goto :cleanup
)

:install_attempt
set /a RETRY_COUNT+=1
echo.
echo [*] Installing .NET Framework 3.5 (Attempt !RETRY_COUNT!/2)...
>> "%LOG_FILE%" echo [INFO] Running DISM NetFx3 install (Attempt !RETRY_COUNT!)

Dism /Online /Enable-Feature /FeatureName:NetFx3 /All /LimitAccess /Source:"!SXS_PATH!" /LogPath:"%LOG_FILE%"
set "DISM_EXIT=%errorlevel%"

if %DISM_EXIT% equ 0 (
    echo.
    echo [OK] .NET Framework 3.5 installed successfully!
    goto :cleanup
)

if %DISM_EXIT% equ 3010 (
    echo.
    echo [OK] .NET Framework 3.5 installed! A system restart is required to finish.
    goto :cleanup
)

echo.
echo [!] DISM returned error code: %DISM_EXIT%
>> "%LOG_FILE%" echo [WARN] DISM failed with exit code %DISM_EXIT%

if !RETRY_COUNT! geq 2 (
    echo [X] Auto-recovery could not resolve the error after 2 attempts.
    goto :show_error_details
)

echo [*] Running automatic error recovery...

echo     - Resetting Windows Update and Installer services...
net stop wuauserv >nul 2>&1
net stop trustedinstaller >nul 2>&1
net start trustedinstaller >nul 2>&1
net start wuauserv >nul 2>&1

if exist "!MOUNT_LETTER!:\sources\install.wim" (
    echo     - Repairing component store using install.wim...
    Dism /Online /Cleanup-Image /RestoreHealth /Source:WIM:"!MOUNT_LETTER!:\sources\install.wim":1 /LimitAccess >> "%LOG_FILE%" 2>&1
) else if exist "!MOUNT_LETTER!:\sources\install.esd" (
    echo     - Repairing component store using install.esd...
    Dism /Online /Cleanup-Image /RestoreHealth /Source:ESD:"!MOUNT_LETTER!:\sources\install.esd":1 /LimitAccess >> "%LOG_FILE%" 2>&1
) else (
    echo     - Running standard component store health check...
    Dism /Online /Cleanup-Image /RestoreHealth >> "%LOG_FILE%" 2>&1
)

echo [*] Retrying .NET Framework 3.5 installation...
goto :install_attempt

:show_error_details
echo.
echo ============================================================================
echo   TROUBLESHOOTING SUMMARY (Exit Code: %DISM_EXIT%)
echo ============================================================================
if "%DISM_EXIT%"=="-2146498529" echo   * Error 0x800f081f: Source files mismatch. ISO version does not match Windows build.
if "%DISM_EXIT%"=="-2146498270" echo   * Error 0x800f0922: Pending Windows Update reboot or low System Reserved space.
if "%DISM_EXIT%"=="-2146498298" echo   * Error 0x800f0906: Source files could not be downloaded/read from ISO.
if "%DISM_EXIT%"=="50"          echo   * Error 50: Parent feature disabled or Windows needs a restart first.
if "%DISM_EXIT%"=="740"         echo   * Error 740: Elevation required. Right-click and Run as Administrator.
echo   * Full log saved to: "%LOG_FILE%"
echo ============================================================================
echo.
choice /C YN /N /M "Open diagnostic log file now? [Y/N]: "
if %errorlevel% equ 1 start notepad.exe "%LOG_FILE%"

:cleanup
echo.
echo [*] Unmounting ISO image...
if defined ISO_PATH (
    powershell -NoProfile -ExecutionPolicy Bypass -Command "Dismount-DiskImage -ImagePath '%ISO_PATH%' -ErrorAction SilentlyContinue | Out-Null"
)
echo.
echo ============================================================================
echo   Creator : %CREATOR_NAME%  ^|  GitHub: %GITHUB_LINK%
echo ============================================================================
pause
exit /b %DISM_EXIT%
```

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
