# AX206 USB Display

A device plugin for small USB displays with an AX206 chip. They are often sold for showing temperatures with AIDA64. In Project MCDU 360° such a display shows what your profile says: a label, a picture or a gauge with live values from your game.

## Is it the right display?

Look in the Windows Device Manager while the display is plugged in. It is one of these displays when there is an entry **USB-Display** under **libusb-win32 devices**, and **Details > Hardware Ids** shows `USB\VID_1908&PID_0102`.

If Windows shows your display as an ordinary monitor instead, use [Generic Monitor](Generic-Monitor).

The plugin is tested with a display of 320 × 240 pixels. It asks the display for its size, so other sizes should work too, but none has been tested yet.

## Set it up

1. Install the driver that came with the display, if you haven't yet (libusb-win32). The plugin does not bring one.
2. Close AIDA64 and any other program that shows something on the display. Only one program can use it at a time.
3. Plug in the display, then start Project MCDU 360°. The app learns the size of the display when it starts.
4. Tick **AX206 USB Display** in the tree of the main window.
5. In the profile editor, choose **SCREEN** under **Displays** and give it a label, a picture or a [gauge overlay](Gauge-Overlays). Save, then **Upload** the profile.

## Settings

Right-click the device and choose **Settings**. The brightness is there; the refresh speed is under **Additional Settings**.

| Setting | What it does |
| --- | --- |
| Brightness | The display has seven steps, and off at 0 percent. |
| Refresh speed (pictures per second) | How often the display shows something new, at most: 1 to 30, normally 10. Low is calm, high is smooth. Choose what looks good to you. |

These displays are slow. On the tested one a whole new picture takes about 0.2 seconds, so it manages about 5 per second, whatever you set. When only a part changes, such as a needle or a number, only that part is sent, and that is much quicker: an area of 100 × 100 pixels takes about 0.03 seconds.

Tips for a smooth gauge:

- Keep the moving parts small. A needle on a still background is quicker than a picture that changes as a whole.
- If the display cannot keep up, it leaves pictures out and shows the newest one.

## If it does not work

**The display cannot be opened.**
Another program is using it, most likely AIDA64. Close that program, also from the icons next to the clock, and connect again. If that does not help, unplug the display and plug it in again.

**The app does not find the display.**
Check the entry in the Device Manager as described above. Without the libusb-win32 driver the plugin cannot see the display.

**The picture does not fill the display, or part of it is missing.**
The display was not connected when the app started, so the app took the usual size of 320 × 240. Start the app again with the display plugged in.

AIDA64 is a trademark of FinalWire. The plugin is not made or endorsed by FinalWire or the maker of the display.
