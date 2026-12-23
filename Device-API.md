# Device API

**Interface version 0.04** · Project MCDU 360° 0.1.0 and later (segment displays: 0.3.0 and later; pixel displays, touch keys, RGB lamps and `OpenWebsite`: 0.4.0 and later)

A device plugin is a Windows DLL that drives one kind of hardware: a panel with keys, and optionally a character screen, segment displays, pixel screens, lamps (plain or RGB), backlights and dials (rotary knobs, double knobs, potentiometers). It **describes** the hardware, so the app can draw it, let profiles use its keys and lamps and show its screen, and it **talks** to the hardware.

Game logic belongs in a plugin: see [Plugin API](Plugin-API). The two kinds are separate DLLs.

## Contents

1. [Binary interface](#binary-interface)
2. [Runtime environment](#runtime-environment)
3. [Lifecycle](#lifecycle)
4. [Constants](#constants)
5. [Records](#records)
6. [Host functions](#host-functions)
7. [Describing the hardware](#describing-the-hardware)
8. [Dials](#dials)
9. [Segment displays](#segment-displays)
10. [Pixel displays](#pixel-displays)
11. [RGB lamps](#rgb-lamps)
12. [Units](#units)
13. [Output](#output)
14. [Settings](#settings)
15. [Preview picture](#preview-picture)
16. [About window and licence](#about-window-and-licence)
17. [Other programs on the hardware](#other-programs-on-the-hardware)
18. [Versioning](#versioning)
19. [Pascal declarations](#pascal-declarations)

## Binary interface

The same rules as for plugins apply (see [Plugin API: Binary interface](Plugin-API#binary-interface)): a **32-bit** Windows DLL, `stdcall` everywhere, C record layout, `int32_t` integers, zero-terminated **UTF-8** strings that stay owned by whoever made them, no exceptions across the boundary.

```c
typedef McduDeviceApi *(__stdcall *McduDeviceInitFunc)(McduDeviceHostApi *host);
/* exported as: Mcdu360DeviceInit */
```

Put your DLL in a folder of its own inside the app's device folder, for example `devices\MyPanel\MyPanel.dll`. The app looks at the device folder and one level of subfolders for DLLs that export `Mcdu360DeviceInit`.

The device API uses these definitions of the plugin API: `MCDU_OK`, `MCDU_ERROR`, `MCDU_LOG_*`, `MCDU_SETTING_*`, `MCDU_LICENSE_*` and `McduSettingDef`.

## Runtime environment

A device plugin runs in a helper process of its own, like a plugin.

- **Rights:** restricted normal rights (no administrator rights, no privileges, cannot start programs; open web pages with `OpenWebsite`, 0.04). Low rights would block USB writes.
- **Threads:** you may call `KeyEvent`, `DialEvent` and `UnitLost` from **any thread**, for example your reader thread. Every call into your DLL comes from the helper's main thread, and `Log` and `WriteSetting` must be called from it too.
- **Output does not wait:** `WriteScreen`, `SetLamp` and `SetBacklight` are sent without waiting for your answer, so the app never stalls on the hardware. Their results are not read.
- **Colours are asked once:** `GetColour` is called for all colours after loading, after `SelectPanel` and after your settings window closes, not per cell.
- **While your settings window is open**, screen output is held back. The app draws every panel again when the window closes.
- **Crashes and hangs:** the app treats your panels as unplugged and keeps running. A call that does not return within 10 seconds counts as a hang (your own windows are exempt). Loading the DLL may take 30 seconds (10 before app version 0.4.1).
- **The user allows it first**, by name, version, maker, licence and SHA-256, as for plugins. Publish the SHA-256 of your DLL with every release, so users can compare it.

## Lifecycle

1. The app calls `Mcdu360DeviceInit(host)`. It refuses the DLL if the result is `NULL`, `Id` is `NULL` or `ApiVersion` is outside the range it supports.
2. It asks `GetBlocker` (if set). A message there ends the app.
3. It reads the description: preview size, screen, keys, lamps, backlights, dials, settings.
4. It hands over the stored settings (`SelectPanel` and `SetSettingValue` per panel), then asks for `GetPreviewImage` and `GetColour`.
5. To connect: `FindUnits`, `OpenUnit`, `BindUnit`, then the screen, lamps and backlights.
6. While connected you report keys and dials; the app sends output.
7. On disconnect, exit or a change of device: `CloseUnit`.
8. `Shutdown` once before the DLL is unloaded.

## Constants

```c
#define MCDU_DEVICE_API_VERSION     4   /* 0.04 */
#define MCDU_DEVICE_API_MIN_VERSION 1
#define MCDU_DEVICE_API_DISPLAYS    2   /* first version with segment displays */
#define MCDU_DEVICE_API_PIXELS      3   /* first version with pixel displays, touch keys, RGB lamps */
#define MCDU_DEVICE_API_WEBSITE  4   /* 0.04: first version with OpenWebsite */

/* Screen colours (McduScreenCell.Colour). Map them to what your hardware shows. */
#define MCDU_COLOUR_BLACK    0
#define MCDU_COLOUR_AMBER    1
#define MCDU_COLOUR_WHITE    2
#define MCDU_COLOUR_CYAN     3
#define MCDU_COLOUR_GREEN    4
#define MCDU_COLOUR_MAGENTA  5
#define MCDU_COLOUR_RED      6
#define MCDU_COLOUR_YELLOW   7
#define MCDU_COLOUR_BROWN    8
#define MCDU_COLOUR_GREY     9
#define MCDU_COLOUR_KHAKI   10

#define MCDU_CELL_SMALL 1          /* McduScreenCell.Flags: small font */

/* McduKeyInfo.Side: line select keys next to the screen */
#define MCDU_SIDE_NONE  0
#define MCDU_SIDE_LEFT  1
#define MCDU_SIDE_RIGHT 2

/* McduKeyInfo.Role: what the key does besides its profile action */
#define MCDU_KEY_ROLE_NONE     0
#define MCDU_KEY_ROLE_BRIGHTER 1   /* every backlight 10 % brighter */
#define MCDU_KEY_ROLE_DIMMER   2   /* every backlight 10 % darker */

/* McduBacklightInfo.Kind: which brightness slider in the app sets it */
#define MCDU_BACKLIGHT_KEYS    0
#define MCDU_BACKLIGHT_DISPLAY 1
#define MCDU_BACKLIGHT_LAMPS   2
#define MCDU_BACKLIGHT_OTHER   3

/* McduDialInfo.Kind */
#define MCDU_DIAL_ENCODER 0        /* endless, reports steps */
#define MCDU_DIAL_DOUBLE  1        /* outer and inner ring on one axis */
#define MCDU_DIAL_POT     2        /* potentiometer: fixed range, reports its position */

/* DialEvent part */
#define MCDU_DIAL_OUTER 0          /* the ring of an encoder or potentiometer; outer ring of a double knob */
#define MCDU_DIAL_INNER 1          /* inner ring of a double knob */
#define MCDU_DIAL_PUSH  2          /* value 1 = pressed, 0 = released */

#define MCDU_DIAL_MAX           1000  /* potentiometer positions 0..MCDU_DIAL_MAX */
#define MCDU_DIAL_DEFAULT_STEPS 20    /* used when McduDialInfo.Steps is 0 */

/* Display types (McduDisplayInfo.Kind). The character screen of GetScreen is
   type MCDU_DISPLAY_CHARACTER; GetDisplay lists the others. */
#define MCDU_DISPLAY_CHARACTER  1     /* rows and columns of characters */
#define MCDU_DISPLAY_SEGMENT    2     /* a row of 7-segment digits */
#define MCDU_DISPLAY_MAX_DIGITS 32    /* most digits of one segment display */
#define MCDU_DISPLAY_DOT        '.'   /* after a digit in WriteDisplay text: its dot is lit */
#define MCDU_DISPLAY_PIXEL      3     /* "Display Screen": a free pixel screen (0.03) */
#define MCDU_DISPLAY_PIXEL_GRID 4     /* "Gridded Display Screen": Cols x Rows cells (0.03) */
#define MCDU_DISPLAY_MAX_PIXELS 8192  /* largest side of a pixel display */
#define MCDU_DISPLAY_MAX_CELLS  64    /* most cells in one direction */
#define MCDU_DISPLAY_DEFAULT_FPS 20   /* redraws per second when MaxFps is 0 */
#define MCDU_PIXEL_BYTES        4     /* WriteDisplayImage: B, G, R, A per pixel */

/* McduLampInfo.Kind (0.03) */
#define MCDU_LAMP_PLAIN 0             /* on or off */
#define MCDU_LAMP_RGB   1             /* any colour: SetLampColour */

/* McduWindowInfo.Flags (0.03) */
#define MCDU_WINDOW_TOPMOST       1   /* stays above other windows */
#define MCDU_WINDOW_CLICK_THROUGH 2   /* the mouse reaches what lies below */
#define MCDU_WINDOW_TRANSPARENT   4   /* what lies below shines through where
                                         the profile sets no background colour */

/* WindowEvent (0.03) */
#define MCDU_WINDOW_MONITOR_GONE 1    /* its monitor is not connected any more: hidden */
#define MCDU_WINDOW_MONITOR_BACK 2    /* its monitor is back: shown again */
```

## Records

```c
typedef struct McduMonitorInfo { /* device API 0.03 */
    const char *Id;        /* stays the same as long as the monitor is on the same socket */
    const char *Name;      /* the model name it reports; not unique */
    int32_t X, Y, W, H;    /* place and size on the desktop, in real pixels */
    int32_t ScalePercent;  /* Windows' scaling for it, 100 = none */
    int32_t IsMain;        /* 1 for the main monitor */
} McduMonitorInfo;

typedef struct McduWindowInfo {  /* device API 0.03 */
    const char *Monitor;    /* McduMonitorInfo.Id; NULL or "" = the main monitor */
    int32_t X, Y, W, H;     /* real pixels from the monitor's top left; W or H 0 = all of it */
    int32_t OpacityPercent; /* 1..100; 0 = 100 */
    int32_t Flags;          /* MCDU_WINDOW_* */
    int32_t MaxFps;         /* most redraws per second; 0 = the display's MaxFps */
} McduWindowInfo;

typedef struct McduDeviceHostApi {
    int32_t ApiVersion;    /* the app's MCDU_DEVICE_API_VERSION */
    void *Context;         /* pass back unchanged */
    void (__stdcall *Log)(void *context, int32_t level, const char *msg);
    void (__stdcall *KeyEvent)(void *context, void *handle, int32_t keyIndex, int32_t pressed);
    void (__stdcall *UnitLost)(void *context, void *handle);
    void (__stdcall *WriteSetting)(void *context, const char *key, const char *value);
    void (__stdcall *DialEvent)(void *context, void *handle, int32_t dialIndex,
                                int32_t part, int32_t value);
    /* device API 0.03: displays the app shows on a monitor */
    int32_t (__stdcall *GetMonitorCount)(void *context);
    int32_t (__stdcall *GetMonitor)(void *context, int32_t index, McduMonitorInfo *info);
    int32_t (__stdcall *PickArea)(void *context, McduWindowInfo *window);
    int32_t (__stdcall *ShowDisplay)(void *context, void *handle, int32_t index,
                                     const McduWindowInfo *window);
    int32_t (__stdcall *HideDisplay)(void *context, void *handle, int32_t index);
    /* device API 0.04: check ApiVersion >= MCDU_DEVICE_API_WEBSITE first */
    int32_t (__stdcall *OpenWebsite)(void *context, const char *url);
} McduDeviceHostApi;

typedef struct McduScreenInfo {
    int32_t Rows, Cols;    /* characters; Rows = 0: no screen */
    int32_t X, Y, W, H;    /* place in the preview */
} McduScreenInfo;

typedef struct McduKeyInfo {
    const char *Name;      /* unique, used in profiles, e.g. "F-PLN" */
    const char *Caption;   /* drawn on the key; may be NULL */
    int32_t Side;          /* MCDU_SIDE_* */
    int32_t Line;          /* 1..6 for line select keys, top to bottom */
    int32_t X, Y, W, H;    /* W = 0: not drawn */
    int32_t Role;          /* MCDU_KEY_ROLE_* */
    int32_t Display;       /* 0.03: index of a Gridded Display Screen + 1; 0 = ordinary key */
    int32_t Cell;          /* 0.03: its cell, row by row from the top left, from 0 */
} McduKeyInfo;

typedef struct McduLampInfo {
    const char *Name;      /* unique, used in profiles, e.g. "FAIL" */
    int32_t X, Y, W, H;
    int32_t Kind;          /* 0.03: MCDU_LAMP_* */
} McduLampInfo;

typedef struct McduDialInfo {
    const char *Name;      /* unique among the dials, e.g. "HDG" */
    const char *Caption;   /* drawn next to the dial; may be NULL */
    int32_t Kind;          /* MCDU_DIAL_ENCODER, _DOUBLE or _POT */
    int32_t HasPush;       /* 1 = can be pressed */
    int32_t Steps;         /* potentiometers: steps over the range (0 = 20); encoders: 0 */
    int32_t X, Y, W, H;    /* drawn round: make it square */
} McduDialInfo;

typedef struct McduDisplayInfo { /* device API 0.02 */
    const char *Name;      /* unique among the displays, e.g. "CODE" */
    int32_t Kind;          /* MCDU_DISPLAY_SEGMENT, _PIXEL or _PIXEL_GRID */
    int32_t Digits;        /* 1..MCDU_DISPLAY_MAX_DIGITS */
    const char *Chars;     /* characters the digits can show; NULL = 0-9, '-' and blank */
    int32_t HasDot;        /* 1 = every digit has a dot */
    int32_t X, Y, W, H;
    /* pixel displays (0.03); segment displays leave them 0 */
    int32_t PixelWidth, PixelHeight; /* pixels, 1..MCDU_DISPLAY_MAX_PIXELS */
    int32_t Cols, Rows;              /* grid: cells across and down; Display Screen: 0 */
    int32_t CellGap, Margin;         /* grid: pixels between cells, pixels at the edge */
    int32_t MaxFps;                  /* most redraws per second; 0 = MCDU_DISPLAY_DEFAULT_FPS */
    int32_t MaxBytesPerSecond;       /* most picture bytes per second; 0 = no limit */
    int32_t Window;                  /* 1 = the app shows it on a monitor (ShowDisplay) */
} McduDisplayInfo;

typedef struct McduBacklightInfo {
    const char *Name;
    int32_t Kind;          /* MCDU_BACKLIGHT_* */
    int32_t DefaultPercent;/* 0..100 */
} McduBacklightInfo;

typedef struct McduScreenCell {
    uint32_t Ch;           /* Unicode code point; 0 or 32 = blank */
    int32_t Colour;        /* MCDU_COLOUR_* */
    int32_t Flags;         /* MCDU_CELL_* */
} McduScreenCell;

typedef struct McduDeviceApi {
    int32_t ApiVersion;          /* set to MCDU_DEVICE_API_VERSION */
    const char *Id;              /* unique, e.g. "maker.model" */
    const char *Name;
    const char *Version;
    const char *Maker;
    const char *Description;
    int32_t PreviewWidth;        /* your coordinate system for the preview */
    int32_t PreviewHeight;
    const char *PreviewImage;    /* picture file next to the DLL; may be NULL */

    int32_t (__stdcall *GetScreen)(McduScreenInfo *info);
    int32_t (__stdcall *GetKeyCount)(void);
    int32_t (__stdcall *GetKey)(int32_t index, McduKeyInfo *info);
    int32_t (__stdcall *GetLampCount)(void);
    int32_t (__stdcall *GetLamp)(int32_t index, McduLampInfo *info);
    int32_t (__stdcall *GetBacklightCount)(void);
    int32_t (__stdcall *GetBacklight)(int32_t index, McduBacklightInfo *info);

    int32_t (__stdcall *GetSettingCount)(void);
    int32_t (__stdcall *GetSetting)(int32_t index, McduSettingDef *def);
    void    (__stdcall *SetSettingValue)(const char *key, const char *value);

    int32_t (__stdcall *FindUnits)(void);
    const char *(__stdcall *GetUnitName)(int32_t index);
    void   *(__stdcall *OpenUnit)(int32_t index);
    void    (__stdcall *CloseUnit)(void *handle);

    int32_t (__stdcall *WriteScreen)(void *handle, const McduScreenCell *cells, int32_t count);
    int32_t (__stdcall *SetLamp)(void *handle, int32_t index, int32_t isOn);
    int32_t (__stdcall *SetBacklight)(void *handle, int32_t index, int32_t percent);
    void    (__stdcall *Shutdown)(void);

    uint32_t (__stdcall *GetColour)(int32_t colour);               /* optional */
    int32_t (__stdcall *ShowConfig)(void *parentWindow);           /* optional */

    const char *Date;            /* "YYYY-MM-DD"; optional */
    const char *Website;         /* optional */
    const char *Copyright;       /* optional */

    int32_t (__stdcall *GetPreviewImage)(const void **data, int32_t *size); /* optional */
    void    (__stdcall *ShowAbout)(void *parentWindow);            /* optional */
    int32_t (__stdcall *SelectPanel)(const char *panel);           /* optional, with BindUnit */
    int32_t (__stdcall *BindUnit)(void *handle, const char *panel);/* optional, with SelectPanel */
    const char *(__stdcall *GetBlocker)(void);                     /* optional */
    const char *(__stdcall *GetLicense)(int32_t which);            /* optional */
    int32_t (__stdcall *GetDialCount)(void);                       /* optional, with GetDial */
    int32_t (__stdcall *GetDial)(int32_t index, McduDialInfo *info);
    /* device API 0.02, optional (GetDisplayCount with GetDisplay; WriteDisplay for segment displays): */
    int32_t (__stdcall *GetDisplayCount)(void);
    int32_t (__stdcall *GetDisplay)(int32_t index, McduDisplayInfo *info);
    int32_t (__stdcall *WriteDisplay)(void *handle, int32_t index, const char *text);
    /* device API 0.03, optional: pixel displays (both or neither), RGB lamps */
    int32_t (__stdcall *WriteDisplayImage)(void *handle, int32_t index, int32_t x, int32_t y,
        int32_t w, int32_t h, const void *pixels);
    int32_t (__stdcall *PresentDisplay)(void *handle, int32_t index);
    int32_t (__stdcall *SetLampColour)(void *handle, int32_t index, uint32_t rgb);
    void    (__stdcall *WindowEvent)(void *handle, int32_t index, int32_t event); /* optional */
} McduDeviceApi;
```

The app zeroes every info record before it calls `GetKey`, `GetLamp`, `GetDial` and so on, so fields you leave alone are 0 or `NULL`. Each `Get...(index, info)` fills `info` for `0 <= index < count` and returns `MCDU_OK`.

## Host functions

**`Log(context, level, msg)`** writes to the app's log (main thread only).

**`KeyEvent(context, handle, keyIndex, pressed)`**: a key of the unit `handle` went down (`pressed` = 1) or up (0). `keyIndex` is the index in your key list. Any thread.

**`DialEvent(context, handle, dialIndex, part, value)`**: a dial moved (see [Dials](#dials)). Any thread.

**`UnitLost(context, handle)`**: the unit stopped responding, for example because it was unplugged. The app then calls `CloseUnit` and reconnects later if the user wants that. Any thread.

**`WriteSetting(context, key, value)`** stores a setting. Main thread, and only while `ShowConfig` runs.

**`OpenWebsite(context, url)`** (0.04 and later) asks the app to open an `https://` address in the user's browser, for a link in one of your windows. Main thread, and only while `ShowConfig` or `ShowAbout` runs. Returns `MCDU_OK` or `MCDU_ERROR`; see [Plugin API: Host functions](Plugin-API#host-functions).

**`GetMonitorCount`, `GetMonitor`, `PickArea`, `ShowDisplay`, `HideDisplay`**: see [Displays on a monitor](#displays-on-a-monitor). Main thread, while the app calls you.

## Describing the hardware

- **Preview:** `PreviewWidth` × `PreviewHeight` is a coordinate system of your choice (for example 1000 × 1600). The screen, every key, lamp and dial is placed in it with `X, Y, W, H`; the app scales it to fit its window.
- **Screen** (`GetScreen`): rows and columns of characters and the screen's place. `Rows = 0` means no screen.
- **Keys:** a unique `Name`, an optional `Caption` and a place. Line select keys next to the screen set `Side` and `Line` (1 to 6); they become the side keys `L1`–`L6` and `R1`–`R6` that profiles set per page. `Role` marks brightness keys: the app then makes all backlights 10 % brighter or darker while they are pressed.
- **Lamps:** a unique `Name` and a place; `Kind` = `MCDU_LAMP_RGB` for a lamp that can show any colour (see [RGB lamps](#rgb-lamps)).
- **Backlights:** a name, the brightness slider that sets it (`Kind`) and a default percentage.
- **Dials:** see below.
- **Segment displays:** see [Segment displays](#segment-displays).
- **Pixel screens and touch keys:** see [Pixel displays](#pixel-displays).

You don't have to write this by hand: the [Layout Designer](Layout-Designer) draws the screen, keys, lamps and dials over a picture of your device and exports them as C, Pascal or [JSON](Layout-JSON), with ready `GetScreen`, `GetKey`, `GetLamp` and `GetDial` functions.

The indexes in these lists are what `KeyEvent`, `DialEvent`, `SetLamp` and `SetBacklight` use. Profiles store key and lamp **names**, so keep names stable between versions of your device plugin.

## Dials

| `Kind` | What it is | What you report with `DialEvent` |
|---|---|---|
| `MCDU_DIAL_ENCODER` | An endless knob with detents. | Part `MCDU_DIAL_OUTER`, value = steps since your last call, positive clockwise. |
| `MCDU_DIAL_DOUBLE` | An outer and an inner ring on one axis. | Part `MCDU_DIAL_OUTER` or `MCDU_DIAL_INNER`, value = steps of that ring. |
| `MCDU_DIAL_POT` | A potentiometer with a fixed range. | Part `MCDU_DIAL_OUTER`, value = new position 0 to 1000. Report it once after `OpenUnit`, then on every change. |

- `HasPush` = 1 for a knob that can be pressed: report `MCDU_DIAL_PUSH` with value 1 when pressed and 0 when released. Potentiometers have no push.
- `Steps` (potentiometers only): how many steps the app makes from the whole range; 0 means 20.
- Report what the hardware did: several steps in one call are fine (the app runs the action once per step, up to 50 per call).
- In the app every part becomes a key of its own named after the dial: `HDG RIGHT`, `HDG LEFT`, `COM OUTER RIGHT`, `COM INNER LEFT`, `VOL UP`, `VOL DOWN`, `HDG PUSH` and so on. So no key name may start with a dial's name followed by a space.

## Segment displays

*Device API 0.02.* Besides the character screen (`GetScreen`, display type `MCDU_DISPLAY_CHARACTER`), a device can have displays of other types. The first other type is `MCDU_DISPLAY_SEGMENT`: a row of 7-segment digits, like the code of a transponder or the speed of an autopilot panel. Labels and fixed symbols printed next to the digits are lamps, not part of the display.

- `GetDisplayCount()` and `GetDisplay(index, info)` list the displays: a unique `Name` (profiles use it, e.g. `CODE`), `Kind`, the number of `Digits` (1 to 32), `Chars` (the characters the digits can show, UTF-8; `NULL` = the digits, `-` and blank), `HasDot` (1 when every digit has a decimal point) and a place on the preview.
- `WriteDisplay(handle, index, text)` shows `text` (UTF-8) on a display of an open unit. The app formats the text: it is right-aligned and exactly `Digits` characters long, and `MCDU_DISPLAY_DOT` (`.`) right after a character lights that digit's dot (only when `HasDot`). Cope with other text anyway: right-align shorter text, cut longer text on the left, show characters you cannot show as blank. The app calls it when the text changes, after `OpenUnit` for every display, and at most about five times a second.
- Turn the digits into segments yourself. The app's preview uses the usual 7-segment font, with bit 0 to 6 = segment a to g (top, top right, bottom right, bottom, bottom left, top left, middle): `0` to `9` = `3F 06 5B 4F 66 6D 7D 07 7F 6F`, `-` = `40`, blank = `00`. Use the same, so the preview matches the hardware.
- Offer all three functions, and set `ApiVersion` to at least `MCDU_DEVICE_API_DISPLAYS` (2): the app reads displays only from device plugins of that version or later. Older apps (device API 0.01) never call them, so the rest of your plugin still works there.
- A display type the app does not know is left out of the preview and the profiles. Leave the dark state to `CloseUnit`: switch the digits off there.

What a display shows is set per profile (see [Profile Format](Profile-Format)): a text with plugin values in braces, and how numbers look (digits used, decimals, sign, leading zeros, text for a missing value).

## Pixel displays

*Device API 0.03.* Two more display types show pictures instead of text. The app draws every pixel; you only send them to the hardware.

| `Kind` | Name in the app | What it is |
|---|---|---|
| `MCDU_DISPLAY_PIXEL` | Display Screen | A free pixel screen, `PixelWidth` × `PixelHeight`. |
| `MCDU_DISPLAY_PIXEL_GRID` | Gridded Display Screen | A pixel screen split into `Cols` × `Rows` cells (`CellGap` pixels between cells, `Margin` pixels at the edge). Each cell shows one key's face: caption, small line, colours and live values set in the profile. |

- List them with `GetDisplayCount` / `GetDisplay` like segment displays. Fill `PixelWidth`, `PixelHeight` (1 to 8192), for grids `Cols` and `Rows` (1 to 64), and your hardware's limits: `MaxFps` (0 = 20) and `MaxBytesPerSecond` (0 = no limit). The app never sends more than that: changes wait and are merged into the next frame.
- **Touch keys:** a cell that can be pressed is an ordinary key in `GetKey` with `Display` = the grid's index + 1 and `Cell` = its cell (row by row from the top left, from 0). Report it with `KeyEvent` like any key. Its place in the preview comes from the cell, so `X, Y, W, H` are ignored. Profiles set cell keys per page, like side keys.
- **`WriteDisplayImage(handle, index, x, y, w, h, pixels)`** sends a changed area: `w` × `h` pixels at `x`, `y`, `MCDU_PIXEL_BYTES` (4) per pixel in the order B, G, R, A (A is always 255), row by row from the top, `w * 4` bytes per row. The bytes are valid only during the call: copy or convert them before you return. **`PresentDisplay(handle, index)`** follows the areas of one frame: show them now (devices that draw at once can return `MCDU_OK` and do nothing).
- After `OpenUnit` the app sends the whole screen once. Offer both functions or neither; `WriteDisplay` may be `NULL` when you have no segment display.
- Darken the screen in `CloseUnit`.

## Displays on a monitor

*Device API 0.03.* A Display Screen does not need hardware of its own: the app can show it in a window on any Windows monitor. The app opens the window, draws it, keeps it on top and looks after the monitors. Your plugin only says which displays to show and where. This suits a plugin that turns monitor areas into displays, and a button frame that is mounted on a monitor: its buttons are ordinary keys, and the app draws the screen behind them.

1. Set `Window` = 1 in `GetDisplay` (only for `Kind` = `MCDU_DISPLAY_PIXEL`). `PixelWidth` and `PixelHeight` are the size used until the display has a window. `WriteDisplayImage` and `PresentDisplay` are not called for it and may stay `NULL`.
2. **`GetMonitorCount(context)`** looks for the connected monitors, **`GetMonitor(context, index, info)`** describes one. Index 0 is the main monitor. Store the `Id`, show the `Name`.
3. **`PickArea(context, window)`** lets the user drag and resize a frame on the real desktop. Fill in where the frame starts. On `MCDU_OK`, `Monitor`, `X`, `Y`, `W` and `H` are the chosen area; `MCDU_NOT_HANDLED` means that the user closed it. The call returns when the user is done, and your settings window is disabled meanwhile. It works only during `ShowConfig`.
4. **`ShowDisplay(context, handle, index, window)`** opens the window or changes the one that is there. Call it in `BindUnit` for every display the user wants to see, and again after your settings changed. `MCDU_OK`: it is shown. `MCDU_NOT_HANDLED`: the monitor is not connected; the app shows the display as soon as it is, and never on another monitor.
5. **`HideDisplay(context, handle, index)`** closes the window. `CloseUnit` closes all windows of the unit.

- All numbers are real pixels, whatever scaling Windows uses, and areas are counted from the monitor's top left corner. An area that does not fit the monitor any more is moved and made smaller until it does.
- `WindowEvent(handle, index, event)` *(optional)* tells you that a window's monitor went away (`MCDU_WINDOW_MONITOR_GONE`) or came back (`MCDU_WINDOW_MONITOR_BACK`), for example for the log. The app has hidden or shown the window already. It reads this field only when one of your displays has `Window` = 1.
- `Flags` with `MCDU_WINDOW_TRANSPARENT`: what lies below shows wherever the profile sets no background colour. What the profile draws keeps its soft edges.
- A profile can say when a screen shows; while it does not, the app hides the window. Your plugin is not told.
- The user can hide all these windows at once with **Hide Monitor Screens** in the app's tray menu.
- Windows appear over programs in windowed or borderless mode, not over exclusive full screen.
- Check `host->ApiVersion >= 3` before you use these host functions.

## RGB lamps

*Device API 0.03.* A lamp with `Kind` = `MCDU_LAMP_RGB` can show any colour. The user picks an on and an off colour per lamp in the profile, and the app calls **`SetLampColour(handle, index, rgb)`** (`0xRRGGBB`, 0 = dark) instead of `SetLamp`. Without `SetLampColour` the app falls back to `SetLamp`. Plain lamps keep `Kind` = `MCDU_LAMP_PLAIN` (0).

## Units

One DLL can drive several connected units of its kind, for example two identical panels side by side.

1. `FindUnits()` looks for connected units and returns how many there are. `GetUnitName(index)` returns a display name. The app stores the name to open the same unit next time, so give units that can be told apart different names. Units with the same name get " #2", " #3" added in the order you list them.
2. `OpenUnit(index)` opens a unit and starts reading it. Return a handle (any non-`NULL` pointer you choose), or `NULL` on failure.
3. `CloseUnit(handle)` stops reading and closes it. After it returns, never call `KeyEvent`, `DialEvent` or `UnitLost` for that handle again.

## Output

- `WriteScreen(handle, cells, count)`: the whole screen, `Rows * Cols` cells, row by row.
- `SetLamp(handle, index, isOn)`: 1 = on, 0 = off.
- `SetBacklight(handle, index, percent)`: 0 to 100.
- `WriteDisplay(handle, index, text)`: the text of a segment display (see [Segment displays](#segment-displays)).
- `WriteDisplayImage` and `PresentDisplay`: pictures of a pixel display (see [Pixel displays](#pixel-displays)).
- `SetLampColour(handle, index, rgb)`: the colour of an RGB lamp (see [RGB lamps](#rgb-lamps)).

Return `MCDU_OK`. The app does not wait for the result.

`GetColour(colour)` *(optional)* returns the colour your screen really shows for an `MCDU_COLOUR_*` number, as `0xRRGGBB`, so the app's preview and profile editor use the same colours.

## Settings

As for plugins: `GetSettingCount` / `GetSetting` list the values the app stores for you, `SetSettingValue` hands them over, and `ShowConfig(parentWindow)` *(optional)* shows your own settings window, modal, owned by the app's `HWND`. Store changed values with `WriteSetting` and return 1 when something changed. The app does not reopen units after a change: apply new values to open units yourself before `ShowConfig` returns.

**Settings per panel** *(optional)*. The user can add several entries of your kind, and each may look different. Offer `SelectPanel` and `BindUnit` (both or neither):

- `SelectPanel(panel)`: `panel` is the app's id for one entry, for example `maker.model` or `maker.model#2`. Keep one set of settings per id, starting from your defaults. Until the next `SelectPanel`, `SetSettingValue`, `ShowConfig`, `GetPreviewImage` and `GetColour` are about that entry, and `WriteSetting` stores into it. Return `MCDU_OK`.
- `BindUnit(handle, panel)`: called right after `OpenUnit`; from then on that unit uses that entry's settings. Return `MCDU_OK`.

Without them, all entries share one set of settings.

## Preview picture

`GetPreviewImage(data, size)` *(optional)* hands the app the bytes of a PNG or JPG file: set `*data` and `*size` and return `MCDU_OK`. Keep the bytes valid until the next call or until the DLL is unloaded. Any other result means "no picture"; the app then tries the file named in `PreviewImage`, then draws a plain dark panel. It is called after loading and again whenever `ShowConfig` returns 1.

The picture is stretched over the whole preview, and the app draws the screen, keys, lamps and dials on top. So it must have the shape of `PreviewWidth` × `PreviewHeight` and show the hardware cropped exactly to its edges. Check pictures a user picks (format, size, shape) and fall back to one that works, logging the reason with `Log`.

## About window and licence

- `Name`, `Version`, `Maker`, `Description`, `Date`, `Website` and `Copyright` are shown in the app's settings and Help > About, exactly as for plugins.
- `ShowAbout(parentWindow)` *(optional)* shows your own About window, modal. Without it the app shows those fields itself.
- `GetLicense(which)` *(optional)* returns your licence (`MCDU_LICENSE_OWN`) and the third-party notices (`MCDU_LICENSE_THIRD_PARTY`) as UTF-8. The user agrees to your licence before the DLL loads for the first time. If you include code under a licence that asks binaries to carry its notice (BSD, MIT), return that notice here.

## Other programs on the hardware

Many devices come with their maker's own program, and two programs on one device get in each other's way. `GetBlocker()` *(optional)* is asked once at start, before any unit is opened. Return `NULL` or `""` when the hardware is free. Otherwise return a message for the user that names the program and says how to close it; the app shows it as an error and quits.

## Versioning

The same rules as for plugins: set `ApiVersion` to `MCDU_DEVICE_API_VERSION` (now `4`, version 0.04; numbers are `major * 100 + minor`, see [Plugin API: Versioning](Plugin-API#versioning)); the app loads device plugins between `MCDU_DEVICE_API_MIN_VERSION` and its own version; a new minor version only adds fields at the end of the records, a new major version is breaking and raises `MCDU_DEVICE_API_MIN_VERSION`; check `host->ApiVersion` before you use a host field that a later version adds. Version 0.02 added the segment displays at the end of `McduDeviceApi`; a device plugin built for 0.01 still loads unchanged. Version 0.03 added pixel displays, touch keys, RGB lamps and displays on a monitor at the ends of `McduKeyInfo`, `McduLampInfo`, `McduDisplayInfo`, `McduDeviceApi` and `McduDeviceHostApi`; the app reads those fields only from plugins whose `ApiVersion` is `MCDU_DEVICE_API_PIXELS` (3) or later. Version 0.04 added `OpenWebsite` at the end of `McduDeviceHostApi`.

## Pascal declarations

Uses `MCDU_OK`, `MCDU_LOG_*`, `PMcduSettingDef` and the other definitions from the [Plugin API](Plugin-API#pascal-declarations).

```pascal
{$PACKRECORDS C}

const
  MCDU_DEVICE_API_VERSION = 4;
  MCDU_DEVICE_API_MIN_VERSION = 1;
  MCDU_DEVICE_API_DISPLAYS = 2;
  MCDU_DEVICE_API_PIXELS = 3;
  MCDU_DEVICE_API_WEBSITE = 4;
  MCDU_DISPLAY_CHARACTER = 1;
  MCDU_DISPLAY_SEGMENT = 2;
  MCDU_DISPLAY_MAX_DIGITS = 32;
  MCDU_DISPLAY_DOT = '.';
  MCDU_DISPLAY_PIXEL = 3;
  MCDU_DISPLAY_PIXEL_GRID = 4;
  MCDU_DISPLAY_MAX_PIXELS = 8192;
  MCDU_DISPLAY_MAX_CELLS = 64;
  MCDU_DISPLAY_DEFAULT_FPS = 20;
  MCDU_PIXEL_BYTES = 4;
  MCDU_LAMP_PLAIN = 0;
  MCDU_LAMP_RGB = 1;
  MCDU_WINDOW_TOPMOST = 1;  MCDU_WINDOW_CLICK_THROUGH = 2;
  MCDU_WINDOW_TRANSPARENT = 4;
  MCDU_WINDOW_MONITOR_GONE = 1;  MCDU_WINDOW_MONITOR_BACK = 2;
  MCDU_DEVICE_ENTRY_NAME = 'Mcdu360DeviceInit';
  MCDU_COLOUR_BLACK = 0;  MCDU_COLOUR_AMBER = 1;  MCDU_COLOUR_WHITE = 2;
  MCDU_COLOUR_CYAN = 3;  MCDU_COLOUR_GREEN = 4;  MCDU_COLOUR_MAGENTA = 5;
  MCDU_COLOUR_RED = 6;  MCDU_COLOUR_YELLOW = 7;  MCDU_COLOUR_BROWN = 8;
  MCDU_COLOUR_GREY = 9;  MCDU_COLOUR_KHAKI = 10;
  MCDU_CELL_SMALL = 1;
  MCDU_SIDE_NONE = 0;  MCDU_SIDE_LEFT = 1;  MCDU_SIDE_RIGHT = 2;
  MCDU_KEY_ROLE_NONE = 0;  MCDU_KEY_ROLE_BRIGHTER = 1;  MCDU_KEY_ROLE_DIMMER = 2;
  MCDU_BACKLIGHT_KEYS = 0;  MCDU_BACKLIGHT_DISPLAY = 1;
  MCDU_BACKLIGHT_LAMPS = 2;  MCDU_BACKLIGHT_OTHER = 3;
  MCDU_DIAL_ENCODER = 0;  MCDU_DIAL_DOUBLE = 1;  MCDU_DIAL_POT = 2;
  MCDU_DIAL_OUTER = 0;  MCDU_DIAL_INNER = 1;  MCDU_DIAL_PUSH = 2;
  MCDU_DIAL_MAX = 1000;  MCDU_DIAL_DEFAULT_STEPS = 20;

type
  // Device API 0.03: displays the app shows on a monitor
  PMcduMonitorInfo = ^TMcduMonitorInfo;
  TMcduMonitorInfo = record
    Id, Name: PAnsiChar;
    X, Y, W, H, ScalePercent, IsMain: Int32;
  end;

  PMcduWindowInfo = ^TMcduWindowInfo;
  TMcduWindowInfo = record
    Monitor: PAnsiChar;
    X, Y, W, H, OpacityPercent, Flags, MaxFps: Int32;
  end;

  PMcduDeviceHostApi = ^TMcduDeviceHostApi;
  TMcduDeviceHostApi = record
    ApiVersion: Int32;
    Context: Pointer;
    Log: procedure(Context: Pointer; Level: Int32; Msg: PAnsiChar); stdcall;
    KeyEvent: procedure(Context, Handle: Pointer; KeyIndex, Pressed: Int32); stdcall;
    UnitLost: procedure(Context, Handle: Pointer); stdcall;
    WriteSetting: procedure(Context: Pointer; Key, Value: PAnsiChar); stdcall;
    DialEvent: procedure(Context, Handle: Pointer; DialIndex, Part, Value: Int32); stdcall;
    // Device API 0.03: displays the app shows on a monitor
    GetMonitorCount: function(Context: Pointer): Int32; stdcall;
    GetMonitor: function(Context: Pointer; Index: Int32; Info: PMcduMonitorInfo): Int32; stdcall;
    PickArea: function(Context: Pointer; Window: PMcduWindowInfo): Int32; stdcall;
    ShowDisplay: function(Context, Handle: Pointer; Index: Int32; Window: PMcduWindowInfo): Int32; stdcall;
    HideDisplay: function(Context, Handle: Pointer; Index: Int32): Int32; stdcall;
    OpenWebsite: function(Context: Pointer; Url: PAnsiChar): Int32; stdcall; // 0.04
  end;

  PMcduScreenInfo = ^TMcduScreenInfo;
  TMcduScreenInfo = record
    Rows, Cols, X, Y, W, H: Int32;
  end;

  PMcduKeyInfo = ^TMcduKeyInfo;
  TMcduKeyInfo = record
    Name, Caption: PAnsiChar;
    Side, Line, X, Y, W, H, Role: Int32;
    Display, Cell: Int32; // device API 0.03
  end;

  PMcduLampInfo = ^TMcduLampInfo;
  TMcduLampInfo = record
    Name: PAnsiChar;
    X, Y, W, H: Int32;
    Kind: Int32; // device API 0.03
  end;

  PMcduDialInfo = ^TMcduDialInfo;
  TMcduDialInfo = record
    Name, Caption: PAnsiChar;
    Kind, HasPush, Steps, X, Y, W, H: Int32;
  end;

  PMcduDisplayInfo = ^TMcduDisplayInfo;
  TMcduDisplayInfo = record
    Name: PAnsiChar;
    Kind, Digits: Int32;
    Chars: PAnsiChar;
    HasDot, X, Y, W, H: Int32;
    // Device API 0.03: pixel displays
    PixelWidth, PixelHeight, Cols, Rows, CellGap, Margin, MaxFps, MaxBytesPerSecond: Int32;
    Window: Int32; // 1 = the app shows it on a monitor
  end;

  PMcduBacklightInfo = ^TMcduBacklightInfo;
  TMcduBacklightInfo = record
    Name: PAnsiChar;
    Kind, DefaultPercent: Int32;
  end;

  PMcduScreenCell = ^TMcduScreenCell;
  TMcduScreenCell = record
    Ch: UInt32;
    Colour, Flags: Int32;
  end;

  PMcduDeviceApi = ^TMcduDeviceApi;
  TMcduDeviceApi = record
    ApiVersion: Int32;
    Id, Name, Version, Maker, Description: PAnsiChar;
    PreviewWidth, PreviewHeight: Int32;
    PreviewImage: PAnsiChar;
    GetScreen: function(Info: PMcduScreenInfo): Int32; stdcall;
    GetKeyCount: function: Int32; stdcall;
    GetKey: function(Index: Int32; Info: PMcduKeyInfo): Int32; stdcall;
    GetLampCount: function: Int32; stdcall;
    GetLamp: function(Index: Int32; Info: PMcduLampInfo): Int32; stdcall;
    GetBacklightCount: function: Int32; stdcall;
    GetBacklight: function(Index: Int32; Info: PMcduBacklightInfo): Int32; stdcall;
    GetSettingCount: function: Int32; stdcall;
    GetSetting: function(Index: Int32; Def: PMcduSettingDef): Int32; stdcall;
    SetSettingValue: procedure(Key, Value: PAnsiChar); stdcall;
    FindUnits: function: Int32; stdcall;
    GetUnitName: function(Index: Int32): PAnsiChar; stdcall;
    OpenUnit: function(Index: Int32): Pointer; stdcall;
    CloseUnit: procedure(Handle: Pointer); stdcall;
    WriteScreen: function(Handle: Pointer; Cells: PMcduScreenCell; Count: Int32): Int32; stdcall;
    SetLamp: function(Handle: Pointer; Index, IsOn: Int32): Int32; stdcall;
    SetBacklight: function(Handle: Pointer; Index, Percent: Int32): Int32; stdcall;
    Shutdown: procedure; stdcall;
    GetColour: function(Colour: Int32): UInt32; stdcall;
    ShowConfig: function(ParentWindow: Pointer): Int32; stdcall;
    Date, Website, Copyright: PAnsiChar;
    GetPreviewImage: function(Data: PPointer; Size: PInt32): Int32; stdcall;
    ShowAbout: procedure(ParentWindow: Pointer); stdcall;
    SelectPanel: function(Panel: PAnsiChar): Int32; stdcall;
    BindUnit: function(Handle: Pointer; Panel: PAnsiChar): Int32; stdcall;
    GetBlocker: function: PAnsiChar; stdcall;
    GetLicense: function(Which: Int32): PAnsiChar; stdcall;
    GetDialCount: function: Int32; stdcall;
    GetDial: function(Index: Int32; Info: PMcduDialInfo): Int32; stdcall;
    GetDisplayCount: function: Int32; stdcall;
    GetDisplay: function(Index: Int32; Info: PMcduDisplayInfo): Int32; stdcall;
    WriteDisplay: function(Handle: Pointer; Index: Int32; Text: PAnsiChar): Int32; stdcall;
    // Device API 0.03 (MCDU_DEVICE_API_PIXELS): pixel displays and RGB lamps.
    WriteDisplayImage: function(Handle: Pointer; Index, X, Y, W, H: Int32; Pixels: Pointer): Int32; stdcall;
    PresentDisplay: function(Handle: Pointer; Index: Int32): Int32; stdcall;
    SetLampColour: function(Handle: Pointer; Index: Int32; Rgb: UInt32): Int32; stdcall;
    WindowEvent: procedure(Handle: Pointer; Index, Event: Int32); stdcall;
  end;

  TMcduDeviceInitFunc = function(Host: PMcduDeviceHostApi): PMcduDeviceApi; stdcall;

// In the library:
//   function Mcdu360DeviceInit(Host: PMcduDeviceHostApi): PMcduDeviceApi; stdcall;
//   exports Mcdu360DeviceInit;
```
