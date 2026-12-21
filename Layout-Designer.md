# Layout Designer

**For device plugin authors** · Developer Kit 0.1.0 and later (segment displays and the screen's display type: 0.3.0 and later; pixel displays, touch cells and RGB lamps: the next version)

The Layout Designer draws the layout of a device: where its screen, keys, lamps, dials and displays (segment displays, Display Screens and Gridded Display Screens) are and what they are called. It exports that layout as a C header, a Pascal include file or JSON, ready for a device plugin (see [Device API](Device-API)). Users of the app don't need it.

## Download

The Layout Designer is part of the **Project MCDU 360° Developer Kit**, not of the app's setup. Get the kit with the [D-Verse Installer](https://github.com/InWeirdPeril/D-Verse/releases/download/installer-v1.2.1/DVerseInstaller.exe) or from the [releases page](https://github.com/InWeirdPeril/D-Verse/releases); see [For Developers](For-Developers#developer-kit). The kit's Start menu has a *Layout Designer* entry; in the zip, run `LayoutDesigner.exe`, which installs nothing. Windows 10 (1803) or 11.

## Workflow

1. **Start** with an empty layout (no screen, no keys), or open a saved `.mcdulayout` file (File > Open, or start the program with the file).
2. **Set the coordinate system.** Picture width and height are the `PreviewWidth` × `PreviewHeight` of your device plugin, for example 1000 × 1600. Everything is placed in these units. The character screen is one of the displays: choose **Add Display** and set its **Display type** to **Character screen** (a device has one at most; **Delete** removes it again, and another display type turns it back into an ordinary display). It is listed as **Screen** under **Displays**. Select it to set its rows and columns (0 rows = no screen) and which rows show small text, e.g. `1, 3, 5` (counted from 0 at the top). Small rows stay in the `.mcdulayout` file and in profile layouts, where the profile editor uses them for new screen rows; the exports leave them out, because the Device API does not carry them.
3. **Trace your device.** View > Background Picture shows a photo or drawing of your device behind the outlines.
4. **Add items.** Add Key, Add Lamp, Add Dial, Add Display, Duplicate and Delete change the item list. A new display starts as a segment display; its **Display type** row makes it a character screen, a Display Screen or a Gridded Display Screen. Drag an item to move it, drag the small square at its lower right corner to resize it. Arrow keys move the selected item by one grid step, Shift+arrow keys resize it.
5. **Name them.** On the right, in its own box, the **Items** tree lists the screen and, in groups, the keys, lamps, dials and displays. The table in the box below it, **Settings of the selected item**, shows only the settings that apply to the item you selected, one row each: its name and caption, its place on the picture (left, top, width, height), then the settings of its kind, and the size of the whole picture under **Device**. Click a value to change it; choices open a drop-down. Under the table you read what the selected setting does. Keys have side and line (for line select keys next to the screen), role (brightness keys) and **Touch cell of** (a Gridded Display Screen) with its cell number; a touch cell key is drawn on that cell. Dials have their kind and either **Can be pushed** or, for potentiometers, **Steps**. Lamps have **Any colour (RGB)** for lamps that can light in any colour. Displays have their **Display type**: a segment display gets the number of digits, whether they have dots and which characters they can show; a Display Screen gets its width and height in pixels; a Gridded Display Screen also gets cells across and down, the gap between cells and the margin. Both pixel types take the most redraws and kilobytes per second the hardware can take (0 = 20 redraws, no byte limit). Names are what profiles store, so keep them stable.
6. **Save** your work as a `.mcdulayout` file (File > Save, Save As).
7. **Export** with File > Export Code (Ctrl+E) and pick the format by file type.

Before exporting, the designer warns about problems a device plugin would trip over: names used twice, side keys that share a line, and keys whose names clash with a dial's parts (a key named `HDG LEFT` next to a dial named `HDG`).

## Export formats

All three use only the public Device API: no other files, units or libraries are needed. Every exported file starts with a note that you may use, change and distribute it freely; it belongs to you (see [Legal](Legal)).

| | C header (`.h`) | Pascal include (`.inc`) | JSON (`.json`) |
|---|---|---|---|
| For | C and C++ plugins | Free Pascal and Delphi plugins | Any language; plugins that read their layout at run time |
| Contains | `LAYOUT_*` constants, `static const` `McduScreenInfo`, `McduKeyInfo[]`, `McduLampInfo[]`, `McduDialInfo[]`, `McduDisplayInfo[]` and ready functions | The same with `TMcduScreenInfo`, `TMcduKeyInfo` and so on | The same data, documented in [Layout JSON](Layout-JSON) |
| Needs | The Plugin API and Device API declarations included first | The Plugin API and Device API declarations (Pascal) first, in the implementation section | A JSON parser |
| Change the layout | Export again and rebuild | Export again and rebuild | Replace the file next to the DLL |

### C header

```c
/* your copies of the API declarations: the Device API needs the Plugin
   API's MCDU_OK, MCDU_ERROR and McduSettingDef too */
#include "mcdu360_plugin.h"
#include "mcdu360_device.h"
#include "DeviceLayout.h"

/* in Mcdu360DeviceInit, when you fill your McduDeviceApi: */
api.PreviewWidth  = LAYOUT_PREVIEW_WIDTH;
api.PreviewHeight = LAYOUT_PREVIEW_HEIGHT;
api.GetScreen     = LayoutGetScreen;
api.GetKeyCount   = LayoutGetKeyCount;
api.GetKey        = LayoutGetKey;
api.GetLampCount  = LayoutGetLampCount;
api.GetLamp       = LayoutGetLamp;
api.GetDialCount  = LayoutGetDialCount;   /* optional: leave out without dials */
api.GetDial       = LayoutGetDial;
api.GetDisplayCount = LayoutGetDisplayCount; /* optional: displays, device API 0.02 (pixel displays 0.03) */
api.GetDisplay    = LayoutGetDisplay;
```

The header defines:

| Name | What it is |
|---|---|
| `LAYOUT_PREVIEW_WIDTH`, `LAYOUT_PREVIEW_HEIGHT` | The coordinate system. |
| `LAYOUT_KEY_COUNT`, `LAYOUT_LAMP_COUNT`, `LAYOUT_DIAL_COUNT`, `LAYOUT_DISPLAY_COUNT` | How many there are. |
| `LAYOUT_SCREEN` | `McduScreenInfo` of the screen. |
| `LAYOUT_KEYS`, `LAYOUT_LAMPS`, `LAYOUT_DIALS`, `LAYOUT_DISPLAYS` | Arrays in the order of the designer's list; only present when the count is above 0. The array index is the index for `KeyEvent`, `SetLamp`, `DialEvent` and `WriteDisplay`. |
| `LayoutGetScreen`, `LayoutGet…Count`, `LayoutGet…` | `static __stdcall` functions with the signatures of the `McduDeviceApi` fields. `LayoutGetKey` and the others return `MCDU_ERROR` for an index out of range. |

Empty captions are `NULL`. The functions and arrays are `static`, so include the header in one source file only.

### Pascal include

```pascal
implementation

{$I DeviceLayout.inc}   // after the Plugin API and Device API declarations

// when you fill your TMcduDeviceApi:
FApi.PreviewWidth := LAYOUT_PREVIEW_WIDTH;
FApi.PreviewHeight := LAYOUT_PREVIEW_HEIGHT;
FApi.GetScreen := @LayoutGetScreen;
FApi.GetKeyCount := @LayoutGetKeyCount;
FApi.GetKey := @LayoutGetKey;
FApi.GetLampCount := @LayoutGetLampCount;
FApi.GetLamp := @LayoutGetLamp;
FApi.GetDialCount := @LayoutGetDialCount;
FApi.GetDial := @LayoutGetDial;
// With displays (ApiVersion 2 or later; pixel displays, touch cells, RGB lamps: 3), also:
FApi.GetDisplayCount := @LayoutGetDisplayCount;
FApi.GetDisplay := @LayoutGetDisplay;
```

The same names as in C, as typed constants and `stdcall` functions. Empty captions are `nil`. Works in `{$mode objfpc}` and `{$mode delphi}`.

### JSON

See [Layout JSON](Layout-JSON) for the format and how a device plugin answers `GetKey` and the others from it.

## The .mcdulayout file

`.mcdulayout` is the designer's own working file (JSON, `"format": "mcdu360.layout"`). It may change between versions of the designer, so don't read it from a device plugin: use an export. Older `.mcdupanel` files open too. The app uses the same format for a profile's own layout (see [Profile Format](Profile-Format)).
