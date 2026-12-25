# Project MCDU 360°

Project MCDU 360° turns a cockpit control unit into a programmable key panel for your games. The keys next to the screen get labels and actions, sorted into pages, and you switch between ready-made profiles, for example one per ship or aircraft.

It works with any game that can be controlled by the keyboard, and with games that a plugin supports directly.

## What it can do

- **Pages of actions:** every page shows labels next to the keys on the side of the screen. A key can press a key or key combination in your game, switch to another page, or go back.
- **Profiles:** a profile holds all pages of one setup. Plugins bring their own profiles; you can change them or build your own from scratch.
- **Live values:** a plugin can show values from the game on the screen, for example a status that changes while you play.
- **Several devices at once:** use two units side by side, for example a captain and a first officer unit, or play different games on different devices at the same time. Each device has its own profile.
- **Cockpits:** keep a complete setup of all your devices and profiles for each game, and load all of it with one double-click ([Cockpits](Cockpits)).
- **Try without hardware:** *Simulate* shows the device on screen, so you can click its keys and try a profile without owning the device.
- **Your own look:** move keys around, change their captions and use a photo of your own device as the picture.
- **Safe plugins:** every plugin runs on its own with limited rights. The app asks you before a new plugin is used, and again whenever its file changes.
- **Only what you use:** each device and each game plugin is installed and updated on its own, in Edit > Settings or with the D-Verse Installer.
- **Updates:** the app looks for a new version once a day and asks before it installs anything. Device and game plugins are checked for new versions too. You can turn this off in Edit > Settings > General.

## Supported devices

| Name | Kind | What it does |
|---|---|---|
| WINCTRL MCDU-32 | Device | Supported (tested with the captain unit). |
| WINCTRL 32 ECAM | Device | Keys, key lights and backlight. Not tested on real hardware yet. |
| WINCTRL CarrierAce PTO 2 | Device | Keys, switches, handles, indicator lights and backlight. Not tested on real hardware yet. |
| WINCTRL ViperAce ICP | Device | Display, keys and thumbwheels. Not tested on real hardware yet; the keys have numbers instead of names until the key layout is known. |
| WINCTRL 32 TCAS | Device | Keys, switch positions, the code display and the ATC FAIL light. Not tested on real hardware yet. |
| [Loupedeck Live](Loupedeck-Live) | Device | Touch keys and touch strips with pictures, gauges and text, knobs, and round buttons with coloured lights. |
| [AX206 USB Display](AX206-USB-Display) | Device | Small USB displays often sold for showing temperatures with AIDA64: pictures, gauges and text. |
| [Generic Monitor](Generic-Monitor) | Device | Up to eight screens on any Windows monitor, also over a game in windowed or borderless mode: pictures, gauges, text and buttons. Needs no hardware of its own. |

## Supported games (Plugins)

| Name | Kind | What it does |
|---|---|---|
| Without plugin | Plugin | No game plugin needed: keys send keys and key combinations to the game in front, switch pages and set the brightness. Works with any game that can be controlled by the keyboard. |
| Elite Dangerous | Plugin | Runs your own key bindings from the game's settings, lights lamps from the ship's state (landing gear, hardpoints, mass lock, heat, low fuel and more) and shows live values such as fuel, the current system and the jumps left on your route. Comes with a ready-made profile. |
| Arma 3 | Plugin | Lights lamps and shows live values from your soldier and vehicle (engine, lights, collision lights, auto hover, speed, altitude, fuel, damage, weapon, fire mode, rounds and more) and runs actions such as lights, engine, gear, flaps, stance and night vision from your device keys. Needs the client-side Arma 3 mod [Project MCDU 360° Link](https://steamcommunity.com/sharedfiles/filedetails/?id=3862968005) in the game (nothing on the server). Comes with a ready-made profile. |
| Star Citizen | Plugin | Lights lamps and shows live values from the game's own telemetry (landing gear, power, master mode, quantum drive, shields, warnings, fuel, location and more) and runs game actions from your device keys, one per key press. Needs *Game Telemetry* turned on in the game's options. Comes with a ready-made profile. Unofficial: neither endorsed nor supported by Roberts Space Industries or Cloud Imperium Games. |

Plugins for individual games add actions and live values; each is installed on its own, see [Installation](Installation#devices-and-game-plugins).

More devices can be added through device plugins.

## System requirements

- Windows 10 (version 1803 or newer) or Windows 11
- A supported device, or none at all to try things out with *Simulate*

Close the maker's own software for the device (for example WinWing SimAppPro) while Project MCDU 360° runs. Two programs on one device get in each other's way.

## Next steps

[Installation](Installation) · [Getting Started](Getting-Started) · [Cockpits](Cockpits) · [Profiles](Profiles) · [Game Plugins](Game-Plugins) · [For Developers](For-Developers)
