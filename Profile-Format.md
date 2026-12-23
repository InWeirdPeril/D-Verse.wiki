# Profile Format

A profile is a UTF-8 JSON file with the extension `.json`. You normally make and change profiles in the app's **profile editor** (main window > New profile / Edit profile), so you rarely need to edit the JSON by hand.

- Profiles that come with a plugin live in the plugin's folder; the plugin lists them with `GetProfile` (see [Plugin API](Plugin-API)). They are replaced when the plugin is rebuilt or updated, so the editor never overwrites them: saving one creates a modified copy.
- Modified profiles (edited copies of plugin profiles) and custom profiles (made with New) live in the **profile folder** (Tools > Settings > Profiles). They are listed under the plugin named in their `plugin` field, or under "Use device without plugin" when they have none.

## How a profile works

- A profile is a flat list of **pages**. A page is one screen design: the title on the top line, plus a label next to each of the 12 side keys and any rows of the screen it sets itself (`lines`, for devices without side keys too).
- The **side keys** (L1–L6 left, R1–R6 right) are set per page.
- **All other keys** (F-PLN, PROG, MCDU MENU, digits, letters…) are set once for the whole profile.
- **Dials** (on devices that have them) have one action per part, e.g. turn right, turn left and push. They are set for the whole profile, and a page can give a part its own action; see [Dials](#dials).
- The **lamps** are also set once for the whole profile; see [Lamps](#lamps). Key and lamp names come from the device plugin; on the WINCTRL MCDU-32 the 9 lamps are FAIL, FM, MCDU, MENU, FM1, IND, RDY, LINE and FM2.
- Every key does one of these. Keys that are not set are **Normal**.

| Mode | `action` | What happens |
|---|---|---|
| Normal | *(empty or left out)* | The app does nothing. The game sees the key as a plain joystick button. |
| Keyboard | `tap:<combo>` | Presses and releases the combo, e.g. `tap:I`, `tap:LCtrl+F1`. |
| Keyboard (hold) | `hold:<combo>` | Holds the combo as long as the panel key is held. |
| Go to page | `page:<id>` | Shows that page. |
| Back | `back` | Shows the page that was on the screen before. |
| Plugin action | the action's id, e.g. `ed.gear` | Passed to the profile's plugin. The editor lists the actions the plugin and its extensions offer; those of an extension start with `@<extension>:`. |

Also understood: `seq:<combo>,<combo>,...` (several taps in a row), `next`, `prev`, `home` (start page) and `reset` (clears remembered on/off states).

## Example

```json
{
  "name": "Generic ship",
  "description": "Shown in the profile's hint",
  "author": "you",
  "version": "1.0",
  "plugin": "elite",
  "startPage": "flight",
  "keys": { "F-PLN": "page:flight", "MCDU MENU": "page:flight", "CLR": "reset" },
  "pages": [
    {
      "id": "flight",
      "title": "FLIGHT",
      "L1": { "small": "SHIP", "label": "FLIGHT RDY", "action": "tap:R" },
      "L2": { "label": "GEAR", "action": "tap:N", "toggle": true, "on": "DOWN", "off": "UP" },
      "R5": { "label": "INFO", "action": "page:info", "colour": "green" },
      "R6": { "label": "RETURN", "action": "back" }
    }
  ]
}
```

## Fields

Profile:
- `name`, `description`, `author`, `version`: shown in the app.
- `basedOn`: set by the editor on a modified profile: the file name of the plugin profile it was copied from. The app shows such a profile as "Modified", one without it as "Custom".
- `plugin`: id of the plugin the profile is for (e.g. `elite`). Leave it out for profiles used without a plugin ("Without plugin").
- `device`: id of the device plugin the profile was made for (e.g. `winctrl.mcdu32`). The editor fills it in on save. Keys and lamps the active device does not have are ignored.
- `startPage`: id of the page shown first. Default: the first page.
- `keys`: the other panel keys, name = action (see key names below).
- `lamps`: the lamps, lamp name (from the device) = lamp settings (see [Lamps](#lamps)).
- `faces` (optional): what keys on a pixel screen show (see [Key faces](#key-faces)).
- `keyOptions` (optional): what keys do when they are held, let go or turned fast, and when they work (see [Key options](#key-options)).
- `values` (optional): values the profile works out itself (see [Calculated values](#calculated-values)).
- `names` (optional): your own names for controls, shown in the editor only: `<kind>:<device name>` = name, kind `key`, `dial`, `lamp` or `display`, e.g. `{ "key:KEY 3": "Gear" }`. Controls not listed keep the device's name.
- `areas` (optional): Virtual Areas, parts of a screen on a monitor that work like keys (see [Virtual Areas](#virtual-areas)).
- `displays` (optional): the segment displays, display name (from the device) = display settings (see [Displays](#displays)).
- `layouts` (optional): the profile's own layouts of the device, made with **Layout** in the profile's menu, one per device type: device id (e.g. `winctrl.mcdu32`) = layout. A profile that names no `device` can run on several devices, and each keeps its own layout, so moving or resizing the screen for one device never changes it on another; units of the same type share one. Each layout says where the screen, keys and lamps are drawn and what the keys say, in the Layout Designer's JSON format (`"format": "mcdu360.layout"`), plus `picture`: the profile's own picture of that device, a PNG or JPG file as base64 (left out for the device's picture). A layout is laid over the device plugin's layout by key and lamp name, so keys it does not know stay where the device plugin puts them. An item with `"disabled": true` is switched off in this profile: it is not drawn, the profile editor lists it under **Disabled**, its key or dial presses are dropped and a lamp stays dark (a touch key also when its screen is switched off). Device types not listed use the device plugin's layout.
- `layout` and `layoutPicture` (older profiles): one layout and picture for the whole profile. They are still read, as the layout of the device id the layout names (else the profile's `device`), and saved as `layouts` from then on.
- `pages`: the pages, in the order the editor shows them.

Page:
- `id`: used by `page:<id>` links. The editor makes it from the title and keeps it when you rename the page.
- `title`: top line of the screen (row 0, centred).
- `faces` (optional): faces of the keys that belong to this page, the same as the profile's `faces`.
- `keyOptions` (optional): the options of the keys of this page, the same as the profile's `keyOptions`; the side keys as `L1`–`R6`.
- `keys` (optional): the keys that belong to this page (any key except the keys next to the screen, which are set under `left`/`right`), key name = action, e.g. `{ "HDG RIGHT": "tap:PageUp" }`. An empty action means Normal. A key listed here shows and works only on this page; on the other pages it is blank and Normal. The editor keeps such a key out of the profile's `keys` and `faces`, and all parts of a dial on the same page. Keys on no page use the profile's `keys` and `faces` on every page.
- `L1`–`L6`, `R1`–`R6`: the side keys, top to bottom. Each has:
  - `label`: big text next to the key (up to 11 characters). Keys that do something get a `<` or `>` arrow and are cyan unless `colour` says otherwise. Normal keys are white, without an arrow.
  - `small`: small text on the line above.
  - `action`: see the table above.
  - `colour`: label colour, one of `white`, `cyan`, `green`, `amber`, `magenta`, `red`, `yellow`, `grey`.
  - `toggle`: `true` makes the app remember on/off for this key and show `on` / `off` text (default `ON` / `OFF`) in green / amber on the small line. The state flips only when the key was really sent. The app cannot read the game's real state; a key set to `reset` clears all remembered states.
- `lines` (optional): rows of a character screen the page sets itself, for any device with a screen, also those without side keys (such as the ICP). In the editor, click a row of the screen, or choose it under **Displays** > **Screen**. Each has:
  - `row`: the screen row, 0 = top. Rows the device's screen does not have are left out on it.
  - `left`, `center`, `right`: text at the left edge, in the middle and at the right edge of the row. Plugin values in braces work as in labels, also several in one text, e.g. `"FUEL {ed.fuel} T"`.
  - `colour`: one of the label colours above; default white.
  - `small`: `true` for small text.

  The title and the side key labels are drawn over the lines. In the editor, row 0's centre is the title, and on a device with side keys the left and right of rows 1 to 12 are the side keys' small lines and labels (the same text as in the key settings).

## Lamps

Click a lamp in the editor's panel picture to set it up. The picture shows the lamps live, so you can watch a trigger work.

```json
"lamps": {
  "FAIL": { "mode": "on", "blink": true, "interval": 300 },
  "FM":   { "mode": "trigger", "match": "all",
            "when": [ { "status": "ed.fuel.pct", "op": "<", "value": "25" } ] },
  "MENU": { "mode": "trigger", "match": "any",
            "when": [ { "key": "flight.L2", "op": "on" },
                      { "page": "info", "op": "shown" } ] }
}
```

Lamp:
- `mode`: `off` (default), `on` (lit while the profile is active) or `trigger` (lit while the conditions match).
- `match`: `all` (AND, default) or `any` (OR).
- `when`: the conditions. Each looks at one of these:
  - `status`: a status value from the profile's plugin. `op` and `value` compare it; which operators make sense depends on the value's type (see [Plugin API](Plugin-API#mcdustatusinfo)): `=`, `!=`, `<`, `<=`, `>`, `>=`, `contains`, or `true` / `false` (no `value`). Numbers use a dot as decimal point.
  - `key`: the remembered on/off state of a side key with `toggle`, written `<page id>.<key>`, e.g. `flight.L2`. `op` is `on` or `off`.
  - `page`: a page id. `op` is `shown` or `hidden`.
- `blink`: `true` makes a lit lamp flash; `interval` is the on and off time in milliseconds (100 to 5000, default 500).
- `colour`, `offColour` (RGB lamps only, such as the round buttons of a Loupedeck Live): the colour when lit and when not lit, as `#RRGGBB` or a label colour name. Defaults: white when lit, dark when not.

Lamps left out are off. A lamp set to `off` keeps its conditions, so you can switch it off and on again in the editor. Deleting a page removes the conditions that look at it.

## Key options

A key can do more than its action, and it can be made to work only at certain times. `keyOptions` lists such keys by name, on the profile for its `keys` and on a page for the page's own keys. Everything in it is optional.

```json
"keyOptions": {
  "KEY 1": { "held": "long", "heldAction": "ed.gear", "after": 500 },
  "KEY 2": { "held": "repeat", "after": 500, "every": 200 },
  "KEY 3": { "release": "tap:F6",
             "match": "all",
             "when": [ { "status": "ed.fuel.pct", "op": ">", "value": "25" } ] },
  "HDG RIGHT": { "fast": "tap:PageUp", "fastWithin": 60 }
}
```

While the key is held:
- `held`: `long` runs another action once the key was held long enough; `repeat` runs the key's own action again and again until it is let go.
- `heldAction` (`long` only): any action of the table above. The key's own action then runs when the key is let go before that, not when it is pressed. A `hold:` action holds its keys from the long press until the key is let go.
- `after`: milliseconds from the press to the long press or the first repeat, 200 to 5000, default 500.
- `every` (`repeat` only): milliseconds from one repeat to the next, 50 to 5000, default 200.

Normal keys, page actions and `hold:` actions do not repeat, and an action that fails stops repeating. Of a dial only the push can be held.

When the key is let go:
- `release`: an action that runs when the key is let go, after everything else the key does. It does not run when the device is unplugged or another profile starts while the key is down. The turning parts of a dial have no release.

When a dial is turned fast (its turning parts only):
- `fast`: the action of a step that comes quickly after the one before it in the same direction, instead of the part's own action. The first step always runs the part's own action.
- `fastWithin`: how quickly, in milliseconds, 10 to 500, default 60.

When the key works:
- `when` and `match`: conditions as for [lamps](#lamps). They are checked when the key is pressed, and again before each repeat; while they do not match, the key does nothing, also not when it is held or let go. A key that was already down keeps its release action.

## Key faces

Keys that sit on a pixel screen (the touch cells of a Gridded Display Screen, such as the 12 keys and the side strips of a Loupedeck Live) show a face drawn by the app. Click such a key in the editor to set it.

```json
"faces": {
  "KEY 1": { "label": "GEAR", "small": "{gear.state}", "colour": "#FFFFFF", "background": "#204080" },
  "KEY 2": {
    "label": "SHIELDS", "labelAt": "bottom", "fit": "fill", "picture": "iVBORw0KGgo...",
    "status": {
      "picture": "iVBORw0KGgo...",
      "match": "all",
      "when": [ { "status": "shields.up", "op": "false" } ]
    }
  }
}
```

Face (by key name):
- `label`: the big text in the middle; long words make the text smaller until they fit.
- `small`: a small line at the top.
- `colour`: text colour, `#RRGGBB` or a label colour name; default light grey.
- `background`: background colour, `#RRGGBB` or a label colour name; default black.
- `picture` (optional): a picture under the text, as a PNG file in base64. The editor makes it the key's size when you choose it (PNG or JPG), so a profile stays small and does not need the file later.
- `fit` (optional): `fit` (default) shows all of the picture, with the background colour where its shape differs from the key; `fill` covers the whole key and cuts off what sticks out.
- `labelAt` (optional): where the label and small line go: `centre` (default), `top`, `bottom` or `hidden` (the picture alone). On a picture the text gets a dark outline.
- `status` (optional): a second picture, shown instead of `picture` while its conditions match. `when` and `match` work as for [lamps](#lamps); `picture` as above.
- `overlay`: a gauge drawn over the face, an SVG drawing whose parts move with plugin values (see [Gauge Overlays](Gauge-Overlays)).
- `shownWhen` (optional, Display Screens and Virtual Areas only): it shows only while its conditions match; `when` and `match` work as for [lamps](#lamps). Otherwise a screen on a monitor is hidden, a screen of a device is blank, and an area is gone and cannot be pressed. Left out: it always shows.

A whole Display Screen (a pixel screen without cells) has a face too, by the name of the display, e.g. `"Screen 1": { "label": "SHIELDS DOWN", "shownWhen": { "when": [ { "status": "shields.up", "op": "false" } ] } }`.

Plugin values in braces work in both texts. A key looks lighter while it is pressed (a key with a picture gets a light frame). A page's `faces` win over the profile's for that page; keys with no face stay black.

## Virtual Areas

A Virtual Area is a part of a [Generic Monitor](Generic-Monitor) screen that works like a key, by mouse or touch. `areas` says where they are:

```json
"areas": [
  { "name": "AREA 1", "screen": "Screen 1", "left": 5, "top": 70, "width": 20, "height": 25 }
],
"pages": [
  { "id": "main", "title": "MAIN",
    "keys": { "AREA 1": "tap:N" },
    "faces": { "AREA 1": { "label": "GEAR", "background": "#285A8C" } } }
]
```

- `name`: its name in this profile. The editor numbers new ones: `AREA 1`, `AREA 2` and so on.
- `screen`: the name of the screen it is on.
- `left`, `top`, `width`, `height`: its place, in percent of the screen, so that it fits a screen of any size.

Everything else is set under that name, exactly as for a key: `keys`, `faces`, `keyOptions` and `names`. An area in a page's `keys` is only there on that page; otherwise it is there on every page. Where areas overlap, the later one in the list is on top. An area without a `background` lets the screen show through. Areas belong to the profile, not to the layout, and a device without a screen of that name leaves them out.

## Displays

Devices with segment displays (rows of 7-segment digits, e.g. the code display of the WINCTRL 32 TCAS; device API 0.02) show what the profile says, the same on every page. Click a display in the editor's picture to set it up; the picture shows it live.

```json
"displays": {
  "CODE": { "template": "{xpdr.code}", "leadingZeros": true, "missing": "----" },
  "SPD":  { "template": "{ap.speed}", "width": 3, "decimals": 0, "sign": "none" }
}
```

Display (by the name the device plugin gives it):
- `template`: what it shows: fixed text, plugin values in braces (see [Placeholders](#placeholders)), or both. Empty or left out: the display stays dark.
- `width`: how many digits the text may use, counted from the right. `0` or left out: all of them.
- `decimals`: digits after the decimal point of a number; left out: as the plugin sends it. A display without decimal points always shows whole numbers (rounded).
- `leadingZeros`: `true` fills a number with zeros on the left up to `width`, e.g. `0042`.
- `sign`: `minus` (default: a minus for negative numbers), `both` (also a plus for positive numbers; segment displays have no plus, so that digit stays dark) or `none`.
- `missing`: shown while a plugin value is missing, e.g. while the game is not running. Left out: a dash on every digit.

Text is right-aligned. Text that does not fit shows dashes, and characters the display cannot show stay dark. Displays left out stay dark.

## Dials

Devices with dials (rotary knobs, double knobs and potentiometers) get keys named after each dial, one per part:

| Dial | Part names |
| --- | --- |
| Encoder `HDG` | `HDG RIGHT`, `HDG LEFT` |
| Double knob `COM` | `COM OUTER RIGHT`, `COM OUTER LEFT`, `COM INNER RIGHT`, `COM INNER LEFT` |
| Potentiometer `VOL` | `VOL UP`, `VOL DOWN` |
| Any dial that can be pushed | `HDG PUSH` |

Each step of a ring runs its part's action once, so turning three detents to the right taps `HDG RIGHT`'s combo three times. Fast steps can run another action (see [Key options](#key-options)). A potentiometer makes a step each time it passes one of the steps its device plugin gives it (20 over the whole range unless the device says otherwise). Set the parts in the profile's `keys` like any key; a page can give a part its own action in its own `keys`:

```json
"keys": { "HDG RIGHT": "tap:PageUp", "HDG LEFT": "tap:PageDown", "HDG PUSH": "page:flight" },
"pages": [
  { "id": "radio", "title": "RADIO", "keys": { "HDG RIGHT": "tap:Up", "HDG LEFT": "tap:Down" } }
]
```

In the profile editor, click a dial on the picture: its right half picks "turn right", its left half "turn left", the middle of a double knob its inner ring, and a right click the push. **Part** switches between the parts, and **Page** puts the whole dial on one page or on every page (Ungrouped).

## Key combos

Key names are US keyboard **positions**: on a German QWERTZ keyboard, `Y` and `Z` are the physical keys labelled Z and Y. The editor's **Record** button fills this in for you from the key you press.

Names: letters, digits, `F1`–`F12`, `LShift`, `RShift`, `LCtrl`, `RCtrl`, `LAlt`, `RAlt`, `Space`, `Enter`, `Esc`, `Tab`, `Backspace`, `Insert`, `Delete`, `Home`, `End`, `PageUp`, `PageDown`, `Up`, `Down`, `Left`, `Right`, `Numpad0`–`Numpad9`, `NumpadPlus`, `NumpadMinus`, `NumpadMultiply`, `NumpadDivide`, `NumpadEnter`, `NumpadPeriod`, `Minus`, `Equals`, `LBracket`, `RBracket`, `Semicolon`, `Apostrophe`, `Grave`, `Backslash`, `Comma`, `Period`, `Slash`, `CapsLock`, `NumLock`, `ScrollLock`, `Oem102` (the extra key next to left Shift on ISO keyboards, `<` on German ones).

The app always sends keyboard actions itself. When the profile has a plugin, the plugin is asked first and may refuse a key press (the Elite Dangerous plugin can be set to allow keys only while the game window has focus).

## Panel key names

`DIR`, `PROG`, `PERF`, `INIT`, `DATA`, `F-PLN`, `RAD NAV`, `FUEL PRED`, `SEC F-PLN`, `ATC COMM`, `MCDU MENU`, `AIRPORT`, `BRT`, `DIM`, `UP`, `DOWN`, `LEFT`, `RIGHT`, `0`–`9`, `.`, `+/-`, `A`–`Z`, `/`, `SP`, `OVFY`, `CLR`, `BLANK1`, `BLANK2`.

## Placeholders

`{time}` (hh:mm:ss) and `{date}` (DD.MM.YYYY) are built in. `{calc.<id>}` is a [calculated value](#calculated-values) of the profile. Anything else is asked from the profile's plugin, e.g. `{ed.gear}`. Pages with placeholders refresh every second.

A side key can show a live value instead of a fixed label: make its `label` just the placeholder, e.g. `"small": "FUEL (T)", "label": "{ed.fuel}"`. In the editor, tick **Show a plugin value instead of the label** and pick the value; the small line above then says what it is.

## Calculated values

`values` on the profile lists values it works out itself, from the plugin's values or from each other:

```json
"values": [
  { "id": "speed", "name": "Speed in km/h", "formula": "{ship.speed} * 3.6", "decimals": 0 },
  { "id": "needle", "name": "Fuel needle", "formula": "{ship.fuel}",
    "curve": "0=0; 50=20; 100=100", "smooth": 300 },
  { "id": "heading", "name": "Heading", "formula": "{ship.heading}", "smooth": 300, "circle": "0..360" }
]
```

Each works everywhere a plugin value does, under the name `calc.<id>`: in texts as `{calc.speed}`, and as `calc.speed` in displays, gauge overlays and conditions.

- `id`: its name in the profile. The editor makes it from the first name and keeps it when you rename the value.
- `name`: the name the editor shows.
- `formula`: how it is worked out (below).
- `curve` (optional): turns the result into another number: points `<from>=<to>` from low to high, separated by `;`. Between two points it goes in a straight line; before the first and after the last point it stays at that point's number.
- `smooth` (optional): milliseconds a change takes to arrive, 0 to 10000, default 0 (at once).
- `circle` (optional): for angles, `0..360` or `-180..180`: smoothing then takes the short way round, from 359 to 1 over 0.
- `decimals` (optional): digits after the point in texts, 0 to 6; left out: as many as needed.

A formula has numbers (with a dot as decimal point), values in braces and:

| | |
| --- | --- |
| Calculating | `+` `-` `*` `/` `%` (remainder) `^` (power) and round brackets |
| Comparing (1 when true, 0 when not) | `=` `<>` `<` `<=` `>` `>=`, joined with `and`, `or`, `not` |
| Choosing | `if(condition, then, else)`, `known({value})` (1 when the value is there) |
| Rounding and limits | `round(x)`, `round(x, decimals)`, `floor`, `ceil`, `trunc`, `abs`, `sign`, `min(a, b)`, `max(a, b)`, `limit(x, lowest, highest)` |
| Others | `sqrt`, `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `atan2(y, x)` (angles in degrees), `pi` |

Values that are true or false count as 1 and 0. While a value the formula needs is missing, the result is missing too and shows as `---`; `if(known({a}), {a}, 0)` puts a number in its place.

## Device combinations

Several devices can be ticked at once. Devices that use the same plugin form a group, and several groups can run at the same time, for example Elite Dangerous on an MCDU-32 and a TCAS-32 while Arma 3 runs on the ICP. Each device still picks its own plugin and profile on the main window.

A profile only ever uses its own plugin and that plugin's extensions: the editor lists only their actions and values, and the profile's keys, values and lamp conditions go to them only.

- An [extension](Game-Plugins#extensions) of the plugin is used with its id in front, `@<extension>:<id>`, e.g. `"action": "@my-extension:alert"` or `"label": "{@my-extension:status}"`. While the extension is not installed or not ticked, such a key does nothing and the log says so; such a value shows `---`; such a lamp condition never matches. The editor marks them "(needs the extension ...)". The same happens to other plugins' actions and values in older profiles.
- Written with the profile's own plugin id, `@<plugin>:<id>` works like the plain id.
- Which devices run together, and with which plugins and profiles, is kept in a [cockpit](Cockpits). Loading another cockpit changes all of them at once.

## Brightness keys

Keys the device plugin marks as brightness keys (on the MCDU-32: `BRT` and `DIM`) make all backlights 10 % brighter or darker, and keep going while held. The new level is saved like the sliders in Settings. By default that is all they do. To also run their action from `keys`, list them in `brightnessAndAction`:

```json
"keys": { "DIM": "tap:F1" },
"brightnessAndAction": [ "DIM" ]
```
