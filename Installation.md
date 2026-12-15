# Installation

## With the D-Verse Installer (recommended)

1. Download the [D-Verse Installer](https://github.com/InWeirdPeril/D-Verse/releases/download/installer-v1.1.0/DVerseInstaller.exe). It is a single program; nothing to unpack.
2. Start it, tick **Project MCDU 360°** and choose **Next**.
3. It downloads the newest version, checks its signature and installs it.
4. On the last page you can start the app right away and let it start with Windows.

## With the setup file

1. Download the newest setup, [MCDU360-Setup-0.2.0.exe](https://github.com/InWeirdPeril/D-Verse/releases/download/mcdu360-v0.2.0/MCDU360-Setup-0.2.0.exe). Older versions are on the [releases page](https://github.com/InWeirdPeril/D-Verse/releases).
2. Run it and follow the steps. On the last page you can start the app right away and let it start with Windows.

The app is installed for your Windows user only, so it needs no administrator rights.

## If Windows warns you

The first time you start a downloaded D-Verse program, Windows may show **Windows protected your PC**. Windows does that for programs it hasn't seen often yet, and D-Verse programs are not yet signed with a paid code signing certificate.

1. Choose **More info**.
2. Check that the file name is right, then choose **Run anyway**.

To make sure your file is genuine:

- Download it only from the links on this page (the GitHub releases of D-Verse).
- Compare its SHA-256 checksum with `SHA256SUMS.txt` on the [releases page](https://github.com/InWeirdPeril/D-Verse/releases). In PowerShell: `Get-FileHash <file>`.
- The D-Verse Installer and the app's updates also check every setup against D-Verse's digital signature and refuse anything else.

This is only about that Windows message. If your antivirus program reports something, see [Troubleshooting](Troubleshooting) and don't turn it off.

## Updates

Once a day the app looks for a newer version and asks you before it downloads and installs it. **Help > Check for Updates** looks right away. You can turn the daily check off in **Tools > Settings > General**.

The plugins and device plugins that come with the app are updated together with it. The Arma 3 mod is not: install its new version as described in [Game Plugins](Game-Plugins#arma-3).

## Uninstalling

Windows Settings > Apps > **Project MCDU 360°** > Uninstall. Your settings stay in `%APPDATA%\ProjectMCDU360` in case you install it again; delete that folder to remove them too.
