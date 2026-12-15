# Game Plugins

A plugin connects Project MCDU 360° to a game. The plugins below come with the app. Pick one in the plugin list below the device list. Each one brings a ready-made profile and its own settings window (the **...** button next to the plugin list).

## Use device without plugin

Works with any game that can be controlled by the keyboard. Nothing to set up: the keys press keys and key combinations in the game in front, switch pages and set the brightness.

## Elite Dangerous

Runs your own key bindings from the game's settings, lights lamps from the ship's state (landing gear, hardpoints, mass lock, heat, low fuel and more) and shows live values such as fuel, the current system and the jumps left on your route.

**Setup:** nothing to install. The plugin reads your key bindings from the game's own settings and the ship's state from the files the game writes while it runs (in `Saved Games\Frontier Developments\Elite Dangerous`). Live values appear once the game runs.

**If the actions do nothing:** the plugin cannot read the game's built-in control presets. Change any key binding in the game's options once, so that the game saves your own preset, then try again.

**Settings window:**
- *Game folder:* leave it empty; the plugin finds the usual folder by itself.
- *Key bindings file:* leave it empty to use the bindings the game uses, or pick a `.binds` file.
- *Only send keys while the game window has focus* (on by default): keeps device keys from typing into other programs. It is not used while *Simulate Device* is on.

## Arma 3

Lights lamps and shows live values from your soldier and vehicle (engine, lights, speed, altitude, fuel, damage, weapon, fire mode, rounds and more) and runs actions such as lights, engine, gear, flaps, stance and night vision from your device keys.

**Setup:** the plugin needs the client-side Arma 3 mod **Project MCDU 360° Link** in the game:

1. The mod comes with the Arma 3 plugin. Open the plugin's folder: in Windows Explorer, type `%LOCALAPPDATA%\Programs\Project MCDU 360\plugins\Arma3\mod` into the address bar (if you chose another folder for the app, look there).
2. Copy the folder `@ProjectMCDU360Link` into your Arma 3 folder.
3. Turn the mod on in the Arma 3 Launcher (Mods), or start the game with `-mod=@ProjectMCDU360Link`.
4. Start a mission. The lamp RDY of the ready-made profile lights up once the game is connected; the plugin's settings window shows the connection too.

When the Arma 3 plugin is updated (Tools > Devices and Plugins), copy the mod again the same way: plugin and mod always have the same version.

**Good to know:**
- The mod runs only on your PC. Servers need nothing; a server that checks mod signatures needs the mod's key (`keys\mcdu360link_1.bikey` in the mod folder), as for any other mod.
- Servers with BattlEye block the mod's helper file until BattlEye knows it. There the lamps stay off and the actions do nothing. Singleplayer, the editor and servers without BattlEye work.
- The mod only runs actions you could do yourself, for example vehicle actions only as driver or pilot.
- *Send actions to the game* in the settings window: turn it off to only show values and light lamps.

## Several games at once

Several devices can run at the same time. Devices that use the same plugin form a group, and different devices can use different plugins, for example Elite Dangerous on one device and Arma 3 on another. Each device has its own profile, and a profile only uses its own plugin's actions and values.

Game names are trademarks of their owners; see [Legal](Legal).
