# For Developers

Project MCDU 360° can be extended with two kinds of DLLs:

- **Plugins** connect the app to a game. They provide actions, live values, their own settings window and their own profiles.
- **Device plugins** connect the app to hardware. They describe the device's keys, lamps, knobs and screen and talk to it.

Both use a plain C interface, so they can be written in any language that can build a Windows DLL (C, C++, Pascal, Rust and others).

The reference documentation follows with the first release:

- Plugin API
- Device API
- Profile format

Your own plugins, device plugins, profiles and layouts belong to you. You choose their licence. See [Legal](Legal).
