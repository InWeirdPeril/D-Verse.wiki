# Installation

## With the D-Verse Installer (recommended)

1. Download the [D-Verse Installer](https://github.com/InWeirdPeril/D-Verse/releases/download/installer-v1.3.3/DVerseInstaller.exe). It is a single program; nothing to unpack.
2. Start it and tick **Project MCDU 360°**. Below it, tick the devices you have (under **Devices**) and the games you play (under **Game Plugins**), then choose **Next**.
3. It downloads the newest versions, checks their signatures and installs them.
4. On the last page you can start the app right away and let it start with Windows.

## With the setup file

1. Download the newest setup, [MCDU360-Setup-0.4.5.exe](https://github.com/InWeirdPeril/D-Verse/releases/download/mcdu360-v0.4.5/MCDU360-Setup-0.4.5.exe). Older versions are on the [releases page](https://github.com/InWeirdPeril/D-Verse/releases).
2. Run it and follow the steps. On the last page you can start the app right away and let it start with Windows.
3. The setup brings the app only. At its first start the app opens the window **Devices and Plugins**: tick your devices and games there and choose **Save**.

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

Once a day the app looks for a newer version and asks you before it downloads and installs it. **Help > Check for Updates** looks right away. You can turn the daily check off in **Edit > Settings > General**.

## Devices and game plugins

Each device plugin (such as the WINCTRL MCDU-32) and each game plugin (such as Elite Dangerous) is installed and updated on its own, so you only get the ones you use. In the app: the **Install** buttons under **Edit > Settings > Devices** and **Plugins**. A tick means installed: tick what you want, untick what you no longer need, and choose **Save**. **Close** closes the window without a change. The app looks for new versions once a day and shows their number in the menu, for example **Edit > Settings (2 Updates)**, and on the tab they belong to. The D-Verse Installer lists them below Project MCDU 360° too.

The first time a device or game plugin is used, the app asks you to agree to its licence (see below); its later versions start without asking unless the licence changes. Everything is checked against D-Verse's digital signature before it is used.

Coming from an older version that brought all of them along? After the update the app offers the ones you had, already ticked.

### Extensions

Some packages add to a game plugin, for example values from a community service. The D-Verse Installer and the **Install** window show them below their game plugin. Ticking one also ticks the plugin it needs. After installing, turn it on in the plugin's **Extensions** window, see [Game Plugins](Game-Plugins#extensions).

### Accepting plugins

New and changed plugins are listed together in the window **Approve Devices and Plugins** before they load:

- **Accept:** a tick agrees to the plugin's licence and lets it load. **License** in the same row shows the licence. **Accept all signed by D-Verse** ticks all of ours at once.
- **Source** says whether D-Verse signed the file and whether it is new or changed. Below the table you see the selected plugin's file, its SHA-256 and what accepting it means.
- **Rights** says what the plugin may do. *Low* (game plugins and extensions): it can read your files, but not change them or control other programs. *Normal* (devices, which need it to talk to the hardware): it can do what other programs you start can do. No plugin ever gets administrator rights.
- **Connects to** says what the plugin contacts outside this computer, if its author names something.
- **Raise** gives the selected plugin normal instead of low rights. Hardly any plugin needs that: only do it when its author explains why and you trust them. The app asks twice, and the first question is whether to *keep* the low rights, so read before you click. The higher rights are for exactly this file and end when it changes, for example with an update. **Lower** takes them back.
- **Compare** opens a window where you paste the SHA-256 the plugin's author publishes; it says whether your file is the same one. For D-Verse plugins, newer releases list it in `SHA256SUMS.txt`.
- **Save** remembers your answers, also a No. The window comes up by itself again only when a plugin is new or has changed.
- **Close** changes nothing. If the window came up while the app was starting, the app ends and asks again the next time you start it. If it came up later, what you have not accepted stays off.

Changed your mind? The **Approve** buttons under **Edit > Settings > Devices** and **Plugins** show all installed devices or plugins, also the ones you declined, and you can tick or untick them there. The lists there, and the one under **Help > About**, show every installed plugin with its status, for example Loaded, Not accepted yet or Declined, and its rights.

The Arma 3 plugin needs a mod in the game. Get it in the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3862968005), which also keeps it up to date; see [Game Plugins](Game-Plugins#arma-3).

## Uninstalling

Windows Settings > Apps > **Project MCDU 360°** > Uninstall. Its device and game plugins go with it. Your settings stay in `%APPDATA%\ProjectMCDU360` in case you install it again; delete that folder to remove them too.
