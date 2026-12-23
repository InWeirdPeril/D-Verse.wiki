# For Developers

Project MCDU 360° can be extended with two kinds of DLLs:

- **Plugins** connect the app to a game. They provide actions, live values, their own settings window and their own profiles.
- **Device plugins** connect the app to hardware. They describe the device's keys, lamps, knobs and screen and talk to it.

Both use a plain C interface (32-bit, `stdcall`, UTF-8 strings), so they can be written in any language that can build a Windows DLL: C, C++, Pascal, Rust and others.

## Developer Kit

The **Project MCDU 360° Developer Kit** has everything in one place:

- the API documentation as offline HTML pages (a copy of the pages below),
- the declarations ready to use: `mcdu360_plugin.h` and `mcdu360_device.h` for C and C++, `Mcdu360Plugin.pas` and `Mcdu360Device.pas` for Free Pascal and Delphi,
- a minimal plugin in C,
- the [Layout Designer](Layout-Designer).

**Download:** in the [D-Verse Installer](https://github.com/InWeirdPeril/D-Verse/releases/download/installer-v1.3.0/DVerseInstaller.exe) (recommended), tick *Project MCDU 360° Developer Kit*; it keeps the kit up to date. Or download `MCDU360-DevKit-Setup-<version>.exe` or, if you would rather install nothing, `MCDU360-DevKit-<version>.zip` from the [releases page](https://github.com/InWeirdPeril/D-Verse/releases). Each kit matches the app release with the same version.

The declarations and the example are under the MIT licence: copy them into your own projects and change them as you like. The declarations are also printed in full on the API pages, so the kit is a convenience, not a requirement.

## Reference

| Page | What it covers |
|---|---|
| [Plugin API](Plugin-API) | Every function and record of the plugin interface, the rules for strings, memory and threads, and a minimal plugin in C. |
| [Device API](Device-API) | The device plugin interface: describing the hardware, units, keys, dials, segment displays, screen output, settings and the preview picture. |
| [Layout Designer](Layout-Designer) | The tool that draws a device's layout and exports it as C, Pascal or JSON for a device plugin. Part of the Developer Kit. |
| [Layout JSON](Layout-JSON) | The JSON export of a layout, field by field, and how a device plugin reads it at run time. |
| [Profile Format](Profile-Format) | The JSON format of profiles: pages, screen rows, keys, lamps, segment displays, dials, placeholders and the profile's own layouts per device type. |

The Plugin API is at **version 0.03** (`ApiVersion` = 3; 0.03 added extensions, `OpenWebsite`, `StoreSecret` and long-press actions), the Device API at **version 0.04** (`ApiVersion` = 4; 0.03 and 0.04 added pixel displays, touch keys, RGB lamps, screens on Windows monitors and `OpenWebsite`). Both came with Project MCDU 360° 0.4.0. Each has its own version, independent of the app's version: a new minor version (0.02) only adds, so a DLL built for 0.01 keeps working; a new major version (1.00) is breaking and needs a rebuild.

Your own plugins, device plugins, profiles and layouts belong to you, and so do the files the Layout Designer exports for you. You choose their licence. See [Legal](Legal).
