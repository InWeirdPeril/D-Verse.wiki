# Layout JSON

**Format `mcdu360.device-layout`, version 1** · written by the [Layout Designer](Layout-Designer) (File > Export Code, JSON)

The layout of a device as plain JSON, for device plugins that read their layout at run time instead of compiling it in. Every field maps one to one to a field of the [Device API](Device-API#records) records, so a plugin copies the values into `McduScreenInfo`, `McduKeyInfo`, `McduLampInfo`, `McduDialInfo` and `McduDisplayInfo`.

## Example

```json
{
  "format" : "mcdu360.device-layout",
  "version" : 1,
  "generator" : "Project MCDU 360° Layout Designer 0.3.0",
  "notice" : "You may use, change and distribute this generated file freely.",
  "deviceId" : "maker.panel",
  "deviceName" : "My Panel",
  "previewWidth" : 1000,
  "previewHeight" : 1600,
  "screen" : { "rows" : 14, "cols" : 24, "x" : 150, "y" : 100, "w" : 700, "h" : 500 },
  "keys" : [
    { "name" : "L1", "caption" : "", "side" : 1, "line" : 1,
      "x" : 40, "y" : 130, "w" : 70, "h" : 50, "role" : 0 },
    { "name" : "BRT", "caption" : "BRT", "side" : 0, "line" : 0,
      "x" : 860, "y" : 700, "w" : 90, "h" : 60, "role" : 1 }
  ],
  "lamps" : [
    { "name" : "FAIL", "x" : 60, "y" : 640, "w" : 80, "h" : 30 }
  ],
  "dials" : [
    { "name" : "HDG", "caption" : "Heading", "kind" : 1, "hasPush" : 1, "steps" : 0,
      "x" : 400, "y" : 1300, "w" : 160, "h" : 160 }
  ],
  "displays" : [
    { "name" : "CODE", "kind" : 2, "digits" : 4, "chars" : "", "hasDot" : 0,
      "x" : 60, "y" : 90, "w" : 380, "h" : 120 }
  ]
}
```

The file is UTF-8 without a byte order mark. The designer writes it indented, but any valid JSON with these fields is fine.

## Top level

| Field | Type | Meaning |
|---|---|---|
| `format` | string | Always `"mcdu360.device-layout"`. Refuse other values. |
| `version` | integer | Format version, now `1`. Refuse a higher version than you know. Later versions only add fields, so ignore fields you don't know. |
| `generator` | string | Program and version that wrote the file. Informational. |
| `notice` | string | The free-to-use note. Informational. |
| `deviceId`, `deviceName` | string | Id and name set in the designer. Informational; your `McduDeviceApi.Id` and `Name` count. |
| `previewWidth`, `previewHeight` | integer | The coordinate system: `McduDeviceApi.PreviewWidth` and `PreviewHeight`. |
| `screen` | object | See below. Always present. |
| `keys`, `lamps`, `dials`, `displays` | array | See below. Always present, possibly empty (`displays` since Layout Designer 0.3.0; older files have none). |

All coordinates (`x`, `y`, `w`, `h`) are integers in preview units: `x`/`y` is the top left corner, measured from the top left of the preview, `w`/`h` the size.

## screen → McduScreenInfo

| Field | Type | Record field |
|---|---|---|
| `rows`, `cols` | integer | `Rows`, `Cols` (characters; `rows` = 0: no screen) |
| `x`, `y`, `w`, `h` | integer | `X`, `Y`, `W`, `H` |

## keys[] → McduKeyInfo

| Field | Type | Record field |
|---|---|---|
| `name` | string | `Name`: unique among the keys, stored in profiles |
| `caption` | string | `Caption`: drawn on the key; `""` means none (pass `NULL`) |
| `side` | integer | `Side`: `MCDU_SIDE_NONE` 0, `_LEFT` 1, `_RIGHT` 2 |
| `line` | integer | `Line`: 1 to 6 for line select keys, else 0 |
| `x`, `y`, `w`, `h` | integer | `X`, `Y`, `W`, `H` (`w` = 0: not drawn) |
| `role` | integer | `Role`: `MCDU_KEY_ROLE_NONE` 0, `_BRIGHTER` 1, `_DIMMER` 2 |
| `display` | integer | `Display`: index of the Gridded Display Screen in `displays` + 1 for a touch cell, 0 for an ordinary key (device API 0.03) |
| `cell` | integer | `Cell`: the touch cell, row by row from the top left, from 0 |

## lamps[] → McduLampInfo

| Field | Type | Record field |
|---|---|---|
| `name` | string | `Name`: unique among the lamps |
| `x`, `y`, `w`, `h` | integer | `X`, `Y`, `W`, `H` |
| `kind` | integer | `Kind`: `MCDU_LAMP_PLAIN` 0, `MCDU_LAMP_RGB` 1 (device API 0.03) |

## dials[] → McduDialInfo

| Field | Type | Record field |
|---|---|---|
| `name` | string | `Name`: unique among the dials |
| `caption` | string | `Caption`; `""` means none |
| `kind` | integer | `Kind`: `MCDU_DIAL_ENCODER` 0, `_DOUBLE` 1, `_POT` 2 |
| `hasPush` | integer | `HasPush`: 1 = can be pressed, 0 = not |
| `steps` | integer | `Steps`: potentiometers only, 0 = 20 |
| `x`, `y`, `w`, `h` | integer | `X`, `Y`, `W`, `H` (make it square) |

## displays[] → McduDisplayInfo

Segment displays (device API 0.02, see [Segment displays](Device-API#segment-displays)) and pixel displays (device API 0.03, see [Pixel displays](Device-API#pixel-displays)). Fields that do not apply to a display's kind are 0 or `""`.

| Field | Type | Record field |
|---|---|---|
| `name` | string | `Name`: unique among the displays |
| `kind` | integer | `Kind`: `MCDU_DISPLAY_SEGMENT` 2, `MCDU_DISPLAY_PIXEL` 3, `MCDU_DISPLAY_PIXEL_GRID` 4 |
| `digits` | integer | `Digits`: 1 to 32 |
| `chars` | string | `Chars`; `""` means `NULL` (the digits, `-` and blank) |
| `hasDot` | integer | `HasDot`: 1 = every digit has a dot, 0 = not |
| `x`, `y`, `w`, `h` | integer | `X`, `Y`, `W`, `H` |
| `pixelWidth`, `pixelHeight` | integer | `PixelWidth`, `PixelHeight`: the resolution of a pixel display |
| `cols`, `rows` | integer | `Cols`, `Rows`: cells of a Gridded Display Screen |
| `cellGap`, `margin` | integer | `CellGap`, `Margin`: pixels between cells and at the edge |
| `maxFps` | integer | `MaxFps`: 0 = 20 |
| `maxBytesPerSecond` | integer | `MaxBytesPerSecond`: 0 = no limit |

The order of the arrays is the order of the indexes: `keys[i]` is key index `i` for `GetKey` and `KeyEvent`, and so on.

## Using it in a device plugin

1. Ship the file next to your DLL, for example `devices\MyPanel\MyPanel.layout.json`. Find your DLL's folder with `GetModuleFileName` on your own module handle; don't rely on the current directory.
2. Read and check it **in `Mcdu360DeviceInit`**, before you return the `McduDeviceApi`: the app reads `PreviewWidth` and `PreviewHeight` from the record and calls `GetScreen`, `GetKeyCount` and the others right after loading. If the file is missing or invalid, log the reason with the host's `Log` and return `NULL` (or fall back to a built-in layout).
3. Keep the strings for as long as the DLL is loaded: the `Name` and `Caption` pointers you hand out must stay valid (see [Binary interface](Plugin-API#binary-interface)). Convert them to zero-terminated UTF-8 once and keep them in your own storage.
4. Answer the calls from what you read:

```c
static McduScreenInfo g_screen;
static McduKeyInfo   *g_keys;   static int32_t g_keyCount;
/* ... lamps and dials the same way, filled while reading the file ... */

static int32_t __stdcall GetKeyCount(void) { return g_keyCount; }

static int32_t __stdcall GetKey(int32_t index, McduKeyInfo *info)
{
    if (index < 0 || index >= g_keyCount) return MCDU_ERROR;
    *info = g_keys[index];
    return MCDU_OK;
}
```

Check what you read the way the designer does: names present and unique, `line` 1 to 6 only on side keys and no two side keys on the same side and line, `kind` 0 to 2, and no key name that starts with a dial's name followed by a space (see [Dials](Device-API#dials)).
