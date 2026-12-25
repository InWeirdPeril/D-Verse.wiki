# Game Plugins

A plugin connects Project MCDU 360° to a game. The plugins below come with the app. You find them in the tree of the main window, below each device. Each one brings a ready-made profile and its own settings window (right-click the plugin and choose **Settings**).

## Without plugin

Works with any game that can be controlled by the keyboard. Nothing to set up: the keys press keys and key combinations in the game in front, switch pages and set the brightness.

## Extensions

An extension adds actions and values from another source to a game plugin. It is a plugin file of its own, often from another author, and it does nothing until you turn it on:

1. Install it under **Edit > Settings > Plugins** with **Install**, or put its folder into the plugin folder, and accept it.
2. Right-click the game plugin in the tree and choose **Extensions** (or select the plugin under **Edit > Settings > Plugins** and choose **Extensions**).
3. Tick the extensions you want and choose **Save**. The game plugins are loaded again for that.

**Settings** and **About** in that window belong to the selected extension. The profile editor then lists its actions and values with the game plugin's own, with the extension's name in front.

Some actions reach other people, for example an alert. The app runs those only when you hold the key for a moment, so a slip of the finger sends nothing.

A profile that uses an extension you do not have still works: only the keys and values of that extension do nothing.

## Elite Dangerous

Runs your own key bindings from the game's settings, lights lamps from the ship's state (landing gear, hardpoints, mass lock, heat, low fuel and more) and shows live values such as fuel, the current system and the jumps left on your route.

**Setup:** nothing to install. The plugin reads your key bindings from the game's own settings and the ship's state from the files the game writes while it runs (in `Saved Games\Frontier Developments\Elite Dangerous`). Live values appear once the game runs.

**If the actions do nothing:** the plugin cannot read the game's built-in control presets. Change any key binding in the game's options once, so that the game saves your own preset, then try again.

**Settings window:**
- *Game folder:* leave it empty; the plugin finds the usual folder by itself.
- *Key bindings file:* leave it empty to use the bindings the game uses, or pick a `.binds` file.
- *Only send keys while the game window has focus* (on by default): keeps device keys from typing into other programs. It does not apply to a simulated device: its keys are not sent while the app is in front, the log shows them instead.
- *Test Connection:* connects once with the passphrase and port you entered (also before you press Save), asks the game for its list of actions and shows the result in the status line: *Connected, 12 actions available*, *Wrong passphrase*, *No passphrase set in the game yet* or *Game not running or telemetry off*. It never runs an action.

## Arma 3

Lights lamps and shows live values from your soldier and vehicle (engine, lights, speed, altitude, fuel, damage, weapon, fire mode, rounds and more) and runs actions such as lights, engine, gear, flaps, stance and night vision from your device keys.

**Setup:** the plugin needs the client-side Arma 3 mod [Project MCDU 360° Link](https://steamcommunity.com/sharedfiles/filedetails/?id=3862968005) in the game:

1. Subscribe to the mod in the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3862968005).
2. Turn the mod on in the Arma 3 Launcher (Mods).
3. Start a mission. The lamp RDY of the ready-made profile lights up once the game is connected; the plugin's settings window shows the connection too.

Steam keeps the mod up to date. Mod and plugin have their own version numbers, so they need not match.

**If you used the copy of the mod that came with version 0.3.0 of the plugin:** newer versions of the plugin no longer bring the mod. Subscribe to it in the Steam Workshop and remove the old local mod from the Arma 3 Launcher, so that the game does not load it twice. If you copied the folder `@ProjectMCDU360Link` into your Arma 3 folder, delete it there. The Workshop version also fixes a crash when you quit Arma 3.

**Good to know:**
- The mod runs only on your PC. Servers need nothing; a server that checks mod signatures needs the mod's key (`keys\mcdu360link_1.bikey` in the mod folder), as for any other mod.
- BattlEye blocks the mod's helper file until BattlEye knows it, also in singleplayer and in the editor. The lamps then stay off and the actions do nothing. To use the mod until then, open the BattlEye page in the Arma 3 Launcher and untick "Enable BattlEye anti-cheat software", and play in singleplayer, in the editor or on servers without BattlEye. Turn the mod off and BattlEye back on before you join a server with BattlEye.
- The mod only runs actions you could do yourself, for example vehicle actions only as driver or pilot.
- *Send actions to the game* in the settings window: turn it off to only show values and light lamps.

## Star Citizen

Lights lamps and shows live values from the game's own telemetry (landing gear, power, master mode, quantum drive, shields, the ship's warning annunciators, fuel, location, your tracked contract and more) and runs game actions such as landing gear, lights, flight ready, quantum mode or master modes from your device keys.

**Setup:**

1. In Star Citizen, open *Options > Comms, FOIP, VR & Head Tracking*.
2. Turn on *Game Telemetry* (lamps and values) and *Game Telemetry Actions* (keys that run game actions).
3. Copy the *Game Telemetry Passphrase* shown there.
4. In Project MCDU 360°, open the Star Citizen plugin's settings window and paste the passphrase. The status line there says *Connected* once the game runs and accepts it, and the lamp RDY of the ready-made profile lights up.

**Good to know:**
- The plugin's folder has a subfolder `drawings` with ready-made SVG drawings for [gauge overlays](Gauge-Overlays): complete gauges, single parts and a set for the Loupedeck Live. Its `README.txt` explains how to connect them to the game's values.
- One key press runs exactly one game action. The plugin never runs an action by itself, never repeats one and never runs one because a value or lamp changed.
- Actions that can be held (such as the radar ping) are held as long as you hold the key, up to 10 seconds.
- Actions the game does not offer to tools can press the key you bound to them in the game instead, but only if you tick *Also press my bound keys for actions the game does not offer* in the settings (off by default). They say *(key)* in the action list, or *(key, off)* while that is off, and then do nothing. They only work while the game window has focus; the plugin reads your bindings from the game's `actionmaps.xml` and never changes any game file.
- The list of game actions comes from the game. It is saved when you close the plugin's settings window, so you can make profiles while the game is not running.
- **Your data:** telemetry is only used for the lamps and values on your device. It is not stored and not sent anywhere: the plugin only connects to the game on this PC. Stored in the app's settings (`%APPDATA%\ProjectMCDU360\settings.ini`, section `Plugin.starcitizen`): your passphrase, encrypted for your Windows user and never written to the log, and the list of game actions. To delete the passphrase, clear it in the settings window and press Save; to delete everything, remove that section (uninstalling the plugin leaves it in place).
- **Support and privacy contact:** inweirdperil@gmail.com

**Settings window:**
- *Game Telemetry Passphrase:* the passphrase from the game's options.
- *Port:* leave it at `2942` unless you changed it in the game. The plugin always connects to the game on this PC.
- *Also press my bound keys for actions the game does not offer* (off by default): turns the key presses described above on.
- *Game folder* and *Channel:* only used for actions the game does not offer, and greyed out while the setting above is off. Leave the folder empty to find it by itself; *Played Last* takes LIVE, PTU, EPTU or HOTFIX, whichever ran last.
- *Only send keys while the game window has focus* (on by default): keeps device keys from typing into other programs. It does not apply to a simulated device: its keys are not sent while the app is in front, the log shows them instead.

The plugin is free to use and to pass on, but not for commercial use (its own licence and the game maker's terms for tools).

This plugin is unofficial and independent. It is neither endorsed nor supported by Roberts Space Industries or Cloud Imperium Games.

## Several games at once

Several devices can run at the same time. Devices that use the same plugin form a group, and different devices can use different plugins, for example Elite Dangerous on one device and Arma 3 on another. Each device has its own profile, and a profile only uses its own plugin's actions and values.

Game names are trademarks of their owners; see [Legal](Legal).
