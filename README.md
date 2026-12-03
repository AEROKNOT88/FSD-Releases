# Flight Sim Dispatch — test builds

This page hosts the **Flight Sim Dispatch (FSD)** installer for test pilots. It holds only the installer download.
There is no source code here.

## Download

Get the newest version from the **[Releases page](../../releases/latest)**. Download `FSD-Setup-<version>.exe`.
That one file installs everything.

`SHA256SUMS.txt` is next to it if you want to check the download:

```powershell
Get-FileHash .\FSD-Setup-1.0.413.exe -Algorithm SHA256
```

The hash it prints must match the line in `SHA256SUMS.txt`.

## Requirements

- Windows 10 or 11, 64-bit.
- Microsoft Flight Simulator 2024 or 2020.
- Microsoft Edge WebView2 Runtime. It is already on most PCs. If it is missing, the installer tells you and gives you
  Microsoft's download link.
- Optional: vPilot, for VATSIM features.

You don't need admin rights. FSD installs for your Windows user only.

## Install

1. Run `FSD-Setup-<version>.exe`.
2. The installer is **not code-signed yet**, so Windows SmartScreen may say "Windows protected your PC". Click
   **More info**, then **Run anyway**.
3. Close vPilot before you install if you want the FSD vPilot plugin added. If vPilot is open, the installer skips the
   plugin. Run the installer again later (Repair) to add it.
4. Start FSD from the desktop or Start menu shortcut **Flight Sim Dispatch**.

### What gets installed

| What | Where |
|---|---|
| The app (it runs on its own, nothing else to install) | `%LOCALAPPDATA%\Programs\Flight Sim Dispatch` |
| Dispatcher voices | Same folder, `Voice` |
| vPilot plugin (only if vPilot is installed and closed) | `%LOCALAPPDATA%\vPilot\Plugins` |
| Your FSD data (settings, flights, fleet) | `%LOCALAPPDATA%\FSD` (created empty on first install) |

## Updating

Download the new `FSD-Setup` and run it. It installs the new version next to the current one and keeps your data.
The two previous versions are kept so you can go back.

To return to the previous version, run this:

```powershell
& "$env:LOCALAPPDATA\Programs\Flight Sim Dispatch\Setup\FSD-Uninstall.exe" --rollback
```

## Uninstall

Go to **Settings → Apps → Installed apps → Flight Sim Dispatch → Uninstall**. This removes the program, the voices,
the shortcuts and the FSD vPilot plugin. It **does not delete your data** in `%LOCALAPPDATA%\FSD`. Delete that folder
yourself if you want it gone.

## Test builds

These are test builds. Expect bugs, and don't rely on FSD for real-world aviation.
