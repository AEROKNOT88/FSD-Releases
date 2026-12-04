# Flight Sim Dispatch — test builds

This page hosts the **Flight Sim Dispatch (FSD)** installer and pilot manual for test pilots. There is no source code
here.

## Download

Get the newest version from the **[Releases page](../../releases/latest)**. Download `FSD-Setup-<version>.exe`.
That one file installs everything.

`SHA256SUMS.txt` is next to it if you want to check the download:

```powershell
Get-FileHash .\FSD-Setup-1.0.428.exe -Algorithm SHA256
```

The hash it prints must match the line in `SHA256SUMS.txt`.

## Pilot manual

**[FSD-Pilot-Manual.pdf](../../releases/latest/download/FSD-Pilot-Manual.pdf)** is on the same Releases page. It covers
installing FSD, planning and briefing, the flight map, ACARS, flying the flight, Fleet and maintenance, and
troubleshooting, with screenshots. Start with the two Quick start chapters.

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

From version 1.0.417, FSD finds new versions itself (see below). You can also download the new `FSD-Setup` and run it. It
installs the new version next to the current one and keeps your data. The two previous versions are kept so you can go
back. If you have 1.0.416 or older, install 1.0.417 or newer by hand once; after that, updates show up inside FSD.

## Automatic updates

FSD checks this page every 4 hours. By default an **UPDATE** button appears in FSD's header and you choose when to
install. To have FSD install updates by itself, turn on **Settings → FSD UPDATES → Install FSD updates automatically**.
It downloads the new version in the background and installs it only when no flight is under way, after a 60-second
notice you can click to postpone. Your data is always kept.

## Rolling back

If a new version has a problem, go to **Settings → FSD UPDATES → ROLL BACK TO &lt;previous version&gt;**. FSD closes and
reopens on the previous version, which is kept on your PC. Your flights and settings don't change, and FSD won't install the
version you left again automatically. A newer fix is offered as usual.

Every version stays on the [Releases page](../../releases). To go back further, download an older `FSD-Setup`, run it and
choose **Install older version**.

## Uninstall

Go to **Settings → Apps → Installed apps → Flight Sim Dispatch → Uninstall**. This removes the program, the voices,
the shortcuts and the FSD vPilot plugin. It **does not delete your data** in `%LOCALAPPDATA%\FSD`. Delete that folder
yourself if you want it gone.

## Test builds

These are test builds. Expect bugs, and don't rely on FSD for real-world aviation.
