# For Developers

Project MCDU 360° can be extended with two kinds of DLLs:

- **Plugins** connect the app to a game. They provide actions, live values, their own settings window and their own profiles.
- **Device plugins** connect the app to hardware. They describe the device's keys, lamps, knobs and screen and talk to it.

Both use a plain C interface (32-bit, `stdcall`, UTF-8 strings), so they can be written in any language that can build a Windows DLL: C, C++, Pascal, Rust and others.

## Reference

| Page | What it covers |
|---|---|
| [Plugin API](Plugin-API) | Every function and record of the plugin interface, the rules for strings, memory and threads, and a minimal plugin in C. |
| [Device API](Device-API) | The device plugin interface: describing the hardware, units, keys, dials, screen output, settings and the preview picture. |
| [Layout Designer](Layout-Designer) | The tool that draws a device's layout and exports it as C, Pascal or JSON for a device plugin. A separate download. |
| [Layout JSON](Layout-JSON) | The JSON export of a layout, field by field, and how a device plugin reads it at run time. |
| [Profile Format](Profile-Format) | The JSON format of profiles: pages, keys, lamps, dials and placeholders. |

Both interfaces are at **version 0.01** (`ApiVersion` = 1). Each has its own version, independent of the app's version: a new minor version (0.02) only adds, so a DLL built for 0.01 keeps working; a new major version (1.00) is breaking and needs a rebuild.

Your own plugins, device plugins, profiles and layouts belong to you, and so do the files the Layout Designer exports for you. You choose their licence. See [Legal](Legal).
