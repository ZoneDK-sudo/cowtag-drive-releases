# CowTag rover drive: releases

Windows app for driving the CowTag rover's two LISHO-100EHA motor drivers over CAN (DSD TECH SH-C30G USB-CAN adapter),
for bench testing and setup by techs on site. This repo holds **only the built releases**; the source lives in a private repo.

## Install

1. Download `CowTagDrive-v<version>-windows.zip` from the latest [release](../../releases/latest) and unzip it anywhere.
2. Double-click **Drive rover.bat** (or `CowTagDrive.exe`). Open it **first**, then power the drivers.
3. The app checks this page for updates (bottom right, **Check for updates**) and installs them with the drivers powered off.

Each release has a `.sha256` file; the app refuses an update whose checksum doesn't match.

## Safety

Rover on blocks with all wheels off the ground for motor tests, and someone at the E-stop.
See `README.txt` and the `guides` folder in the zip.
