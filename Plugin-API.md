# Plugin API

**Interface version 0.02** · Project MCDU 360° 0.1.0 and later (`SendKeys`: 0.3.0 and later)

A plugin is a Windows DLL that connects Project MCDU 360° to a game or another program. It can offer:

- **actions** that keys on the device run,
- **live values** that pages show and lamps react to,
- its own **profiles**,
- its own **settings window** and **About window**,
- its **licence texts**,
- and it hears every **key press and release** on the devices that use it.

Hardware is driven by a different kind of DLL, the device plugin: see [Device API](Device-API). Profiles are described in [Profile Format](Profile-Format).

## Contents

1. [Binary interface](#binary-interface)
2. [Runtime environment](#runtime-environment)
3. [Lifecycle](#lifecycle)
4. [Constants](#constants)
5. [Records](#records)
6. [Host functions](#host-functions)
7. [Plugin functions](#plugin-functions)
8. [Actions handled by the app](#actions-handled-by-the-app)
9. [Versioning](#versioning)
10. [Minimal plugin](#minimal-plugin)
11. [Pascal declarations](#pascal-declarations)

## Binary interface

| Topic | Rule |
|---|---|
| File | A Windows DLL, **32-bit (x86)**, the same as the app. |
| Entry point | One exported function, undecorated name `Mcdu360PluginInit`. |
| Calling convention | `stdcall` (`__stdcall`) for the entry point and every function pointer, in both directions. |
| Record layout | C layout with natural alignment (`#pragma pack` default; Free Pascal `{$PACKRECORDS C}`). |
| Integers | `int32_t`, signed. Booleans are `int32_t` with 1 = true, 0 = false. |
| Strings | Zero-terminated **UTF-8** (`const char *`). `NULL` and `""` both mean "none" where a field is optional. |
| String ownership | Strings you return stay **yours**: they must stay valid until your next function is called (static or cached memory is fine). Strings the app passes in are only valid **during the call**: copy what you keep. Nothing is ever freed across the boundary. |
| Exceptions | Must never leave the DLL. Catch everything inside every exported function and callback. |
| Results | `MCDU_OK` (0) for success, `MCDU_ERROR` (-1) for failure, `MCDU_NOT_HANDLED` (1) where a function says so. |

```c
typedef McduPluginApi *(__stdcall *McduPluginInitFunc)(McduHostApi *host);
/* exported as: Mcdu360PluginInit */
```

The app keeps the `host` pointer valid until it unloads the DLL. The record you return must stay valid just as long; a global variable is the usual choice.

### Where plugins go

Put your DLL in a folder of its own inside the app's plugin folder, for example `plugins\MyPlugin\MyPlugin.dll`, with your profiles and other files next to it. The app looks at the plugin folder and one level of subfolders for DLLs that export `Mcdu360PluginInit`. The user can choose another plugin folder in Settings > Plugins.

## Runtime environment

The app never loads a plugin into its own process. Every plugin DLL runs in a helper process of its own, which loads the DLL and passes the calls on. For your code this means:

- **One thread.** Every call into your DLL comes from the same thread, the helper's main thread. Call the host functions from that thread too.
- **The user allows it first.** The first time your DLL loads, and again whenever the file changes, the app shows the user its name, version, maker, licence, file and SHA-256 hash and asks whether to accept it. Fill in `Name`, `Version` and `Maker`, and publish the SHA-256 of the DLL itself (not only of your download) with every release: users can compare it in that window. PowerShell: `Get-FileHash <file>`.
- **Low rights.** Your plugin runs with low integrity: it can read files and use the network, but it cannot write files, the registry or other programs, and it cannot start programs. Store settings with `Host.WriteSetting`.
- **No sending of keys.** Windows drops key presses that a low-rights process sends to a game window, so the app sends keyboard actions itself (see [Actions handled by the app](#actions-handled-by-the-app)). For keys your plugin only knows at run time, ask the app with `SendKeys` (0.02).
- **Timeouts.** A call that does not return within 10 seconds counts as a hang: the app ends the helper and logs it. Your settings and About windows are exempt and may stay open as long as the user wants.
- **Crashes stay yours.** If your DLL crashes, the app logs it and keeps running without it.
- **No console.** Standard input and output belong to the helper; anything written there is lost. Use `Host.Log`.

## Lifecycle

1. The app calls `Mcdu360PluginInit(host)` and reads the returned record. It refuses the plugin if the result is `NULL`, `Id` is `NULL` or `ApiVersion` is outside the range it supports.
2. It calls `GetSettingCount` and `GetSetting` for each index, then `SetSettingValue` once per setting with the stored value, or your default.
3. It calls `RefreshProfiles` / `GetProfile`, `RefreshActions` / `GetAction` and `RefreshStatuses` / `GetStatus` to fill its lists.
4. While a profile that uses your plugin is active:
   - a key set to one of your actions calls `ExecuteAction(action, 1)` when it goes down and `ExecuteAction(action, 0)` when it comes up,
   - every key press and release calls `KeyEvent`,
   - placeholders and lamp triggers call `GetValue`, about 20 times a second.
5. `ShowConfig` and `ShowAbout` are called when the user opens your windows.
6. `Shutdown` is called once before the DLL is unloaded (when the app ends or the user reloads plugins).

## Constants

```c
#define MCDU_PLUGIN_API_VERSION     2   /* 0.02, the version this document describes */
#define MCDU_PLUGIN_API_SEND_KEYS   2   /* 0.02: first version with McduHostApi.SendKeys */
#define MCDU_PLUGIN_API_MIN_VERSION 1   /* the oldest version the app loads */

/* Results */
#define MCDU_OK           0
#define MCDU_ERROR       -1
#define MCDU_NOT_HANDLED  1

/* Log levels */
#define MCDU_LOG_INFO    0
#define MCDU_LOG_WARNING 1
#define MCDU_LOG_ERROR   2
#define MCDU_LOG_DEBUG   3   /* app versions up to 0.3.1 show it as MCDU_LOG_INFO */

/* McduSettingDef.Kind */
#define MCDU_SETTING_BOOL   0   /* "0" or "1" */
#define MCDU_SETTING_INT    1   /* whole number between MinValue and MaxValue */
#define MCDU_SETTING_TEXT   2   /* free text */
#define MCDU_SETTING_FOLDER 3   /* folder path */
#define MCDU_SETTING_CHOICE 4   /* one of the ';'-separated values in Choices */
#define MCDU_SETTING_COLOUR 5   /* "#RRGGBB" */

/* McduStatusInfo.ValueType */
#define MCDU_STATUS_BOOL   0    /* "1" or "0" (also true/false, on/off, yes/no) */
#define MCDU_STATUS_INT    1    /* whole number, e.g. "42" */
#define MCDU_STATUS_FLOAT  2    /* number with '.' as decimal point, e.g. "0.75" */
#define MCDU_STATUS_STRING 3    /* any text */

/* McduKeyState.Toggle */
#define MCDU_TOGGLE_NONE -1
#define MCDU_TOGGLE_OFF   0
#define MCDU_TOGGLE_ON    1

/* GetLicense(which) */
#define MCDU_LICENSE_OWN         0
#define MCDU_LICENSE_THIRD_PARTY 1
```

## Records

### McduKeyState

What happened to one key of one device. It only states facts about the device, nothing about profiles or settings.

```c
typedef struct McduKeyState {
    int32_t Size;          /* sizeof(McduKeyState) as filled in by the app */
    const char *Panel;     /* device id, e.g. "winctrl.mcdu32" or "winctrl.mcdu32#2" */
    const char *PanelName; /* name the user sees, e.g. "WINCTRL MCDU-32 #2" */
    const char *Key;       /* key name, e.g. "L1", "F-PLN", "HDG RIGHT" */
    int32_t Pressed;       /* 1 while down, 0 when up */
    int32_t HeldMs;        /* down: how long so far; up: how long it was held */
    int32_t PressCount;    /* presses since the device's profile was started */
    int32_t Toggle;        /* MCDU_TOGGLE_*: on/off state of a side key set to toggle */
    int32_t Value;         /* dials only, else 0 (see below) */
} McduKeyState;
```

- `Key`: `L1`–`L6` and `R1`–`R6` for the side keys, other keys as the device plugin names them.
- `Toggle`: `MCDU_TOGGLE_ON` or `MCDU_TOGGLE_OFF` for a side key set to toggle on the page shown, else `MCDU_TOGGLE_NONE`. In `KeyEvent` it already shows the new state.
- **Dials** come as keys named after the dial: `HDG RIGHT` / `HDG LEFT` (encoder), `COM OUTER RIGHT`, `COM OUTER LEFT`, `COM INNER RIGHT`, `COM INNER LEFT` (double knob), `VOL UP` / `VOL DOWN` (potentiometer) and `HDG PUSH`. Every step of a ring is one press and release.
- `Value`: for a potentiometer's keys its position, 0 to 1000. For an encoder's turn keys the ring's steps since the profile was started, clockwise positive. Use it to set a game value directly instead of counting steps.

### McduSettingDef

A value you want the app to store for you.

```c
typedef struct McduSettingDef {
    const char *Key;          /* unique within the plugin, e.g. "FocusCheck" */
    const char *Caption;      /* what the value is, for people */
    const char *Hint;         /* may be NULL */
    const char *DefaultValue;
    const char *Choices;      /* MCDU_SETTING_CHOICE only, e.g. "Low;Medium;High" */
    int32_t Kind;             /* MCDU_SETTING_* */
    int32_t MinValue;         /* MCDU_SETTING_INT only */
    int32_t MaxValue;
} McduSettingDef;
```

The app draws no settings for you; `Caption`, `Hint`, `Kind`, `Choices`, `MinValue` and `MaxValue` only describe the value.

### McduProfileInfo

A profile your plugin brings along.

```c
typedef struct McduProfileInfo {
    const char *Id;
    const char *Name;
    const char *Description;
    const char *FileName;     /* full path of a profile JSON file, see Profile Format */
} McduProfileInfo;
```

### McduActionInfo

An action your plugin offers to the profile editor.

```c
typedef struct McduActionInfo {
    const char *Id;           /* stored in the profile, passed to ExecuteAction */
    const char *Name;         /* e.g. "Landing gear" */
    const char *Category;     /* groups the list, e.g. "Flight"; may be NULL */
    const char *Description;  /* one line of help; may be NULL */
    const char *Caption;      /* suggested label, up to 11 characters; may be NULL */
} McduActionInfo;
```

`Id` must not start with `tap:`, `hold:`, `seq:`, `page:` or `@`, and must not be `back`, `next`, `prev`, `home` or `reset`.

### McduStatusInfo

A value that lamp triggers can compare.

```c
typedef struct McduStatusInfo {
    const char *Id;           /* read with GetValue(Id); also usable as {Id} */
    const char *Name;
    const char *Category;     /* may be NULL */
    const char *Description;  /* may be NULL */
    int32_t ValueType;        /* MCDU_STATUS_* */
} McduStatusInfo;
```

| `ValueType` | `GetValue` returns | Conditions the editor offers |
|---|---|---|
| `MCDU_STATUS_BOOL` | `1` / `0` | is true, is false |
| `MCDU_STATUS_INT` | a whole number | = ≠ < ≤ > ≥ |
| `MCDU_STATUS_FLOAT` | a number with a dot | = ≠ < ≤ > ≥ |
| `MCDU_STATUS_STRING` | any text | equals, does not equal, contains (not case-sensitive) |

### McduHostApi

The app's side, passed to `Mcdu360PluginInit`.

```c
typedef struct McduHostApi {
    int32_t ApiVersion;   /* the app's MCDU_PLUGIN_API_VERSION */
    void *Context;        /* pass back unchanged on every call */
    void    (__stdcall *Log)(void *context, int32_t level, const char *msg);
    void    (__stdcall *RequestRedraw)(void *context);
    void    (__stdcall *WriteSetting)(void *context, const char *key, const char *value);
    int32_t (__stdcall *GetKeyState)(void *context, const char *panel, const char *key,
                                     McduKeyState *state);
    int32_t (__stdcall *IsSimulating)(void *context);
    /* 0.02 and later: check ApiVersion >= MCDU_PLUGIN_API_SEND_KEYS first */
    int32_t (__stdcall *SendKeys)(void *context, const char *keys, int32_t pressed);
} McduHostApi;
```

### McduPluginApi

Your side, returned from `Mcdu360PluginInit`. Fields marked *optional* may be `NULL`; all others must be set.

```c
typedef struct McduPluginApi {
    int32_t ApiVersion;          /* set to MCDU_PLUGIN_API_VERSION */
    const char *Id;              /* short unique id, e.g. "elite" */
    const char *Name;
    const char *Version;         /* e.g. "1.2.0" */
    const char *Maker;           /* person or company */
    const char *Description;     /* one or two sentences */

    int32_t (__stdcall *GetSettingCount)(void);
    int32_t (__stdcall *GetSetting)(int32_t index, McduSettingDef *def);
    void    (__stdcall *SetSettingValue)(const char *key, const char *value);

    int32_t (__stdcall *RefreshProfiles)(void);
    int32_t (__stdcall *GetProfile)(int32_t index, McduProfileInfo *info);

    int32_t (__stdcall *ExecuteAction)(const char *action, int32_t pressed);
    int32_t (__stdcall *GetValue)(const char *name, char *buffer, int32_t bufferSize);

    void    (__stdcall *Shutdown)(void);

    int32_t (__stdcall *RefreshActions)(void);
    int32_t (__stdcall *GetAction)(int32_t index, McduActionInfo *info);

    int32_t (__stdcall *RefreshStatuses)(void);
    int32_t (__stdcall *GetStatus)(int32_t index, McduStatusInfo *info);

    int32_t (__stdcall *ShowConfig)(void *parentWindow);      /* optional */

    const char *Date;            /* "YYYY-MM-DD"; optional */
    const char *Website;         /* "https://..."; optional */
    const char *Copyright;       /* e.g. "2026 Your Name"; optional */

    void    (__stdcall *ShowAbout)(void *parentWindow);       /* optional */
    void    (__stdcall *KeyEvent)(const McduKeyState *state); /* optional */
    const char *(__stdcall *GetLicense)(int32_t which);       /* optional */
} McduPluginApi;
```

## Host functions

**`Log(context, level, msg)`** writes an entry to the app's log. `level` is `MCDU_LOG_*`. Use `MCDU_LOG_DEBUG` for details that only help to find a problem. The log shows date, time, level and text; line breaks in `msg` become spaces.

**`RequestRedraw(context)`** asks the app to draw the current page again, for example when a value shown on it changed.

**`WriteSetting(context, key, value)`** stores one of your settings in the app's settings file. It only works **while `ShowConfig` runs**. The value comes back through `SetSettingValue` at the next start, so keep `key` in your setting list.

**`GetKeyState(context, panel, key, state)`** fills `state` with the current state of one key. Set `state->Size = sizeof(McduKeyState)` first. `panel` is a device id from an earlier `KeyEvent`, or `""` for the first device in use. Returns `MCDU_OK`, or `MCDU_NOT_HANDLED` for an unknown device or key.

**`IsSimulating(context)`** returns 1 while the user simulates the device in the app (key presses then come from clicks on the app's picture, so the app window is in front), else 0. Skip checks for the game window's focus while it returns 1, and grey out such options in your settings window.

**`SendKeys(context, keys, pressed)`** (0.02 and later) asks the app to send keys for one of your actions, for example the key the player bound to a game function in the game's own settings. `keys` is a keyboard action as in profiles: `"tap:LShift+L"`, `"hold:Space"`, `"seq:A,B"`. `pressed` is the value your `ExecuteAction` got: call `SendKeys` on press and on release with it, so `hold:` keys go down and up with the device key (`tap:` and `seq:` are sent on press). It only works **while the app waits for your `ExecuteAction`**; at any other time the app refuses with `MCDU_ERROR` and logs it, so a plugin cannot type into other programs on its own. Returns `MCDU_OK` when the keys were sent, else `MCDU_ERROR` (for example an unknown key name); return that from `ExecuteAction`, so the label turns red when nothing was sent. The field is missing in apps that speak plugin API 0.01 (Project MCDU 360° 0.1.0): check `ApiVersion >= MCDU_PLUGIN_API_SEND_KEYS` before you call it.

## Plugin functions

**`GetSettingCount()`** returns how many settings you have. **`GetSetting(index, def)`** fills `def` for `0 <= index < count` and returns `MCDU_OK`.

**`SetSettingValue(key, value)`** hands you a stored value: once per setting after loading, and again after your settings window stored a change.

**`RefreshProfiles()`** scans your profiles again and returns how many there are. **`GetProfile(index, info)`** fills `info` and returns `MCDU_OK`.

**`ExecuteAction(action, pressed)`** runs one of your actions. `pressed` is 1 when the key goes down and 0 when it comes up. Return `MCDU_OK` when done, `MCDU_NOT_HANDLED` for an id you don't know, `MCDU_ERROR` on failure. It is also asked before the app sends a keyboard action (see below).

**`GetValue(name, buffer, bufferSize)`** copies the current value of `name` into `buffer` as UTF-8, zero-terminated, at most `bufferSize` bytes including the terminator. Return its length in bytes, or -1 when you don't know `name`. Conditions on an unknown value never match. It is called often, so keep it fast.

**`Shutdown()`** is called once before the DLL is unloaded. Close windows, threads and connections here.

**`RefreshActions()`** builds your list of actions again (from a file, another program, a web service) and returns how many there are. It runs after loading and when the user presses Refresh in the profile editor. **`GetAction(index, info)`** fills `info`. The strings must stay valid until the next `RefreshActions`.

**`RefreshStatuses()`** / **`GetStatus(index, info)`** do the same for status values.

**`ShowConfig(parentWindow)`** *(optional)* shows your own settings window, modal. `parentWindow` is the app's window handle (`HWND`); make it the owner of your window. Store each changed value with `Host.WriteSetting`, use the new values right away, and return 1 when something changed, else 0. After a 1 the app saves its settings and calls `RefreshProfiles`. When it is `NULL`, the app greys out the settings button.

**`ShowAbout(parentWindow)`** *(optional)* shows your own About window, modal, owned by `parentWindow`. When it is `NULL`, the app shows `Name`, `Version`, `Maker`, `Description`, `Date`, `Website` and `Copyright` in a window of its own. The app shows `Date` as DD.MM.YYYY, opens only `http://` and `https://` websites, and drops a leading "Copyright", "(c)" or "©" from `Copyright`.

**`KeyEvent(state)`** *(optional)* is called on every press and release of every key of a device whose profile uses your plugin, whatever the key is set to, after the app has run the key's action. Only take note; don't block.

**`GetLicense(which)`** *(optional)* returns a licence text as UTF-8: `MCDU_LICENSE_OWN` for your own licence, `MCDU_LICENSE_THIRD_PARTY` for the notices of what you include. Return `NULL` or `""` for none. The app shows both texts in a License window with two tabs, and the user has to agree to your licence before your DLL loads for the first time. Without `GetLicense` both tabs are greyed out.

## Actions handled by the app

A profile key's action is one of these:

| Action | Who handles it |
|---|---|
| `page:<id>`, `back`, `next`, `prev`, `home`, `reset` | The app. Never reaches the plugin. |
| `tap:<combo>`, `hold:<combo>`, `seq:<combo>,<combo>,...` | The app sends the keys, after asking the plugin (below). |
| `@<plugin>:<id>` | Older profiles only: the profile's plugin when <plugin> is its id; any other plugin's action does nothing (a profile only uses its own plugin). |
| anything else | The profile's plugin, through `ExecuteAction`. |

**Keyboard actions.** Before the app sends a key press, it calls `ExecuteAction` with the keyboard action, for example `ExecuteAction("tap:LCtrl+F1", 1)`. Return `MCDU_ERROR` to refuse it (for example because the game window has no focus); any other result lets the app send it. Key releases are always sent, so no key is left down. Don't send keys yourself: Windows drops them. Use `SendKeys` instead.

## Versioning

- Version numbers are whole numbers, `major * 100 + minor`, written as `major.minor`: `1` is version 0.01, `100` would be 1.00. The app's About window shows them that way.
- Set `McduPluginApi.ApiVersion` to `MCDU_PLUGIN_API_VERSION` of the version you build against (now `2`, version 0.02).
- The app loads plugins with `MCDU_PLUGIN_API_MIN_VERSION <= ApiVersion <= ` its own `MCDU_PLUGIN_API_VERSION` and refuses others.
- A new **minor** version (0.01 → 0.02) only **adds fields at the end** of the records or new optional functions. The meaning of existing fields does not change, so a plugin built for 0.01 keeps working with later apps.
- A new **major** version (→ 1.00) is a breaking change. `MCDU_PLUGIN_API_MIN_VERSION` then rises to it, and plugins built for older versions are refused until they are rebuilt.
- The API version is independent of the app's version. Number your own DLL however you like; the app only looks at `ApiVersion`.
- `McduHostApi.ApiVersion` tells you which version the app speaks. Before you use a field that a later version adds, check that `host->ApiVersion` is high enough.
- `McduKeyState.Size` tells you how much of the record the app filled in.

## Minimal plugin

A complete plugin in C with one action and one value. Build it as a 32-bit DLL.

```c
#include <string.h>
#include <stdio.h>
#include "mcdu360_plugin.h"   /* the declarations from this page */

static McduHostApi *host;
static McduPluginApi api;
static int counter;

static int32_t __stdcall NoCount(void) { return 0; }
static int32_t __stdcall NoItem(int32_t i, void *p) { return MCDU_ERROR; }
static void    __stdcall NoSetting(const char *k, const char *v) { }
static void    __stdcall Shutdown(void) { }

static int32_t __stdcall RefreshActions(void) { return 1; }
static int32_t __stdcall GetAction(int32_t i, McduActionInfo *info) {
    if (i != 0) return MCDU_ERROR;
    info->Id = "hello.count"; info->Name = "Count up";
    info->Category = "Hello"; info->Description = "Adds one to the counter.";
    info->Caption = "COUNT";
    return MCDU_OK;
}

static int32_t __stdcall ExecuteAction(const char *action, int32_t pressed) {
    if (strcmp(action, "hello.count") == 0) {
        if (pressed) { counter++; host->RequestRedraw(host->Context); }
        return MCDU_OK;
    }
    return MCDU_NOT_HANDLED;   /* keyboard actions and others: let the app decide */
}

static int32_t __stdcall GetValue(const char *name, char *buffer, int32_t size) {
    if (strcmp(name, "hello.counter") != 0) return -1;
    return snprintf(buffer, size, "%d", counter);
}

__declspec(dllexport) McduPluginApi *__stdcall Mcdu360PluginInit(McduHostApi *h) {
    host = h;
    memset(&api, 0, sizeof api);
    api.ApiVersion = MCDU_PLUGIN_API_VERSION;
    api.Id = "hello"; api.Name = "Hello"; api.Version = "1.0.0";
    api.Maker = "You"; api.Description = "Counts key presses.";
    api.GetSettingCount = NoCount;
    api.GetSetting = (void *)NoItem;
    api.SetSettingValue = NoSetting;
    api.RefreshProfiles = NoCount;
    api.GetProfile = (void *)NoItem;
    api.ExecuteAction = ExecuteAction;
    api.GetValue = GetValue;
    api.Shutdown = Shutdown;
    api.RefreshActions = RefreshActions;
    api.GetAction = GetAction;
    api.RefreshStatuses = NoCount;
    api.GetStatus = (void *)NoItem;
    return &api;
}
```

With MSVC, add a `.def` file (`EXPORTS Mcdu360PluginInit`) so the name stays undecorated. With MinGW, link with `-Wl,--kill-at`.

A profile then uses `"action": "hello.count"` on a key and `{hello.counter}` in a label.

## Pascal declarations

The same interface for Free Pascal and Delphi.

```pascal
{$PACKRECORDS C}

const
  MCDU_PLUGIN_API_VERSION = 2;
  MCDU_PLUGIN_API_SEND_KEYS = 2;
  MCDU_PLUGIN_API_MIN_VERSION = 1;
  MCDU_PLUGIN_ENTRY_NAME = 'Mcdu360PluginInit';
  MCDU_OK = 0;  MCDU_ERROR = -1;  MCDU_NOT_HANDLED = 1;
  MCDU_LOG_INFO = 0;  MCDU_LOG_WARNING = 1;  MCDU_LOG_ERROR = 2;
  MCDU_LOG_DEBUG = 3; // app versions up to 0.3.1 show it as MCDU_LOG_INFO
  MCDU_SETTING_BOOL = 0;  MCDU_SETTING_INT = 1;  MCDU_SETTING_TEXT = 2;
  MCDU_SETTING_FOLDER = 3;  MCDU_SETTING_CHOICE = 4;  MCDU_SETTING_COLOUR = 5;
  MCDU_STATUS_BOOL = 0;  MCDU_STATUS_INT = 1;  MCDU_STATUS_FLOAT = 2;  MCDU_STATUS_STRING = 3;
  MCDU_TOGGLE_NONE = -1;  MCDU_TOGGLE_OFF = 0;  MCDU_TOGGLE_ON = 1;
  MCDU_LICENSE_OWN = 0;  MCDU_LICENSE_THIRD_PARTY = 1;

type
  PMcduKeyState = ^TMcduKeyState;
  TMcduKeyState = record
    Size: Int32;
    Panel, PanelName, Key: PAnsiChar;
    Pressed, HeldMs, PressCount, Toggle, Value: Int32;
  end;

  PMcduHostApi = ^TMcduHostApi;
  TMcduHostApi = record
    ApiVersion: Int32;
    Context: Pointer;
    Log: procedure(Context: Pointer; Level: Int32; Msg: PAnsiChar); stdcall;
    RequestRedraw: procedure(Context: Pointer); stdcall;
    WriteSetting: procedure(Context: Pointer; Key, Value: PAnsiChar); stdcall;
    GetKeyState: function(Context: Pointer; Panel, Key: PAnsiChar;
      State: PMcduKeyState): Int32; stdcall;
    IsSimulating: function(Context: Pointer): Int32; stdcall;
    SendKeys: function(Context: Pointer; Keys: PAnsiChar; Pressed: Int32): Int32; stdcall; // 0.02
  end;

  PMcduSettingDef = ^TMcduSettingDef;
  TMcduSettingDef = record
    Key, Caption, Hint, DefaultValue, Choices: PAnsiChar;
    Kind, MinValue, MaxValue: Int32;
  end;

  PMcduProfileInfo = ^TMcduProfileInfo;
  TMcduProfileInfo = record
    Id, Name, Description, FileName: PAnsiChar;
  end;

  PMcduActionInfo = ^TMcduActionInfo;
  TMcduActionInfo = record
    Id, Name, Category, Description, Caption: PAnsiChar;
  end;

  PMcduStatusInfo = ^TMcduStatusInfo;
  TMcduStatusInfo = record
    Id, Name, Category, Description: PAnsiChar;
    ValueType: Int32;
  end;

  PMcduPluginApi = ^TMcduPluginApi;
  TMcduPluginApi = record
    ApiVersion: Int32;
    Id, Name, Version, Maker, Description: PAnsiChar;
    GetSettingCount: function: Int32; stdcall;
    GetSetting: function(Index: Int32; Def: PMcduSettingDef): Int32; stdcall;
    SetSettingValue: procedure(Key, Value: PAnsiChar); stdcall;
    RefreshProfiles: function: Int32; stdcall;
    GetProfile: function(Index: Int32; Info: PMcduProfileInfo): Int32; stdcall;
    ExecuteAction: function(Action: PAnsiChar; Pressed: Int32): Int32; stdcall;
    GetValue: function(Name, Buffer: PAnsiChar; BufferSize: Int32): Int32; stdcall;
    Shutdown: procedure; stdcall;
    RefreshActions: function: Int32; stdcall;
    GetAction: function(Index: Int32; Info: PMcduActionInfo): Int32; stdcall;
    RefreshStatuses: function: Int32; stdcall;
    GetStatus: function(Index: Int32; Info: PMcduStatusInfo): Int32; stdcall;
    ShowConfig: function(ParentWindow: Pointer): Int32; stdcall;
    Date, Website, Copyright: PAnsiChar;
    ShowAbout: procedure(ParentWindow: Pointer); stdcall;
    KeyEvent: procedure(State: PMcduKeyState); stdcall;
    GetLicense: function(Which: Int32): PAnsiChar; stdcall;
  end;

  TMcduPluginInitFunc = function(Host: PMcduHostApi): PMcduPluginApi; stdcall;

// In the library:
//   function Mcdu360PluginInit(Host: PMcduHostApi): PMcduPluginApi; stdcall;
//   exports Mcdu360PluginInit;
```

In Free Pascal, a DLL that shows LCL windows (`ShowConfig`, `ShowAbout`) needs `Interfaces` in the library's uses clause and `Application.Initialize` once before the first form.
