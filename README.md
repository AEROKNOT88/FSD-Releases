# vOCC — Virtual Operations Control Centre · test builds

This page hosts the **vOCC** installer and pilot manual for test pilots. There is no source code here.

vOCC was called **Flight Sim Dispatch (FSD)** up to version 1.0.679. It is the same program: your flights, fleet and
settings carry over, and an installed FSD updates itself to vOCC.

## User agreement

vOCC asks you to accept the [User Agreement and Privacy Notice](USER_AGREEMENT.md) when you first start it.

## Download

Get the newest version from the **[Releases page](../../releases/latest)**. Download `vOCC-Setup-<version>.exe`
(versions up to 1.0.679 are named `FSD-Setup-<version>.exe`). That one file installs everything.

`SHA256SUMS.txt` is next to it if you want to check the download:

```powershell
Get-FileHash .\vOCC-Setup-<version>.exe -Algorithm SHA256
```

The hash it prints must match the line in `SHA256SUMS.txt`.

## Pilot manual

The pilot manual (PDF) is attached to each release on the [Releases page](../../releases/latest). It covers
installing vOCC, planning and briefing, the flight map, ACARS, flying the flight, Fleet and maintenance, and
troubleshooting, with screenshots. Start with the two Quick start chapters.

## Requirements

- Windows 10 or 11, 64-bit.
- Microsoft Flight Simulator 2024 or 2020.
- Microsoft Edge WebView2 Runtime. It is already on most PCs. If it is missing, the installer tells you and gives you
  Microsoft's download link.
- Optional: vPilot, for VATSIM features.

You don't need admin rights. vOCC installs for your Windows user only.

## Install

1. Run `vOCC-Setup-<version>.exe`.
2. The installer is **not code-signed yet**, so Windows SmartScreen may say "Windows protected your PC". Click
   **More info**, then **Run anyway**.
3. Close vPilot before you install if you want the vOCC vPilot plugin added. If vPilot is open, the installer skips the
   plugin. Run the installer again later (Repair) to add it.
4. Start vOCC from the desktop or Start menu shortcut **vOCC**.

### What gets installed

| What | Where |
|---|---|
| The app (it runs on its own, nothing else to install) | `%LOCALAPPDATA%\Programs\vOCC` (an install made before 1.0.680 stays in `%LOCALAPPDATA%\Programs\Flight Sim Dispatch`) |
| Dispatcher voices | Same folder, `Voice` |
| vPilot plugin (only if vPilot is installed and closed) | `%LOCALAPPDATA%\vPilot\Plugins` |
| Your data (settings, flights, fleet) | `%LOCALAPPDATA%\FSD` (the folder keeps its old name so nothing is lost; created empty on first install) |

## Updating

vOCC finds new versions itself (see below). You can also download the new `vOCC-Setup` and run it. It installs the new
version next to the current one and keeps your data. The two previous versions are kept so you can go back. If you
have FSD 1.0.416 or older, install a newer version by hand once; after that, updates show up inside the app.

## Automatic updates

vOCC checks this page every 4 hours. By default an **UPDATE** button appears in the header and you choose when to
install. To have vOCC install updates by itself, turn on **Settings → vOCC UPDATES → Install vOCC updates
automatically**. It downloads the new version in the background and installs it only when no flight is under way,
after a 60-second notice you can click to postpone. Your data is always kept.

## Rolling back

If a new version has a problem, go to **Settings → vOCC UPDATES → ROLL BACK TO &lt;previous version&gt;**. vOCC closes
and reopens on the previous version, which is kept on your PC. Your flights and settings don't change, and vOCC won't
install the version you left again automatically. A newer fix is offered as usual.

Every version stays on the [Releases page](../../releases). To go back further, download an older setup file, run it
and choose **Install older version**.

## Uninstall

Go to **Settings → Apps → Installed apps → vOCC Virtual Operations Control Centre → Uninstall** (an older install may
still be listed as Flight Sim Dispatch). This removes the program, the voices, the shortcuts and the vOCC vPilot plugin.
It **does not delete your data** in `%LOCALAPPDATA%\FSD`. Delete that folder yourself if you want it gone.

## Test builds

These are test builds. Expect bugs, and don't rely on vOCC for real-world aviation.
