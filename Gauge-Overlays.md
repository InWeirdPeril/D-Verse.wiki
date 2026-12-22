# Gauge Overlays

A gauge overlay is a drawing laid over a key's picture, or over a whole Display Screen, whose parts move with live values from the game plugin: a needle that turns, a bar that fills, a warning that shows or hides, a readout that shows a number.

The drawing is a normal **SVG file**, the standard vector picture format. Draw it in any program that saves SVG, such as Inkscape (free), Figma or Illustrator. The app needs no special format: it only needs to know which parts of the drawing should move.

Overlays work on screens the app draws itself: the keys of a Gridded Display Screen (for example the 12 keys of a Loupedeck Live), a Gridded Display Screen as a whole (behind its keys) and free Display Screens, such as the screens a [Generic Monitor](Generic-Monitor) shows on your PC's monitors.

## 1. Draw the gauge

- Draw the gauge at about the size of the key or screen, for example 90 × 90 for a Loupedeck key. The drawing is scaled to fit and centred, keeping its shape.
- Leave the background empty (transparent) if the key's picture should show through.
- Give every part that moves a short **ID**, for example `needle`, `bar`, `value`, `warning`.
  - Inkscape: select the part, open **Object > Object Properties** (Ctrl+Shift+O), type the ID and click **Set**.
  - Figma and Illustrator: the layer name becomes the ID when you export to SVG (Illustrator: tick "Layer Names" under Object IDs in the SVG options).
- Draw a needle pointing straight up, the way it should look in the middle of its range.
- Draw a bar completely full.
- A readout is a text element; its text is replaced by the value.
- Parts are drawn in the order of the file, so a hub drawn after the needle stays on top of it.

Only what the drawing itself contains is used: embedded pictures work, linked files and animations do not. Files over 1 MB are refused.

## 2. Add it in the profile editor

1. Click the key (or choose the screen under **Displays** in the list on the right).
2. Under **Gauge overlay**, set **Overlay** to **Choose an SVG file**. The drawing is copied into the profile, so the file is no longer needed afterwards.
3. The **Moving parts** window opens. Click **Add** for each part that moves and set:
   - **Element**: the part's ID.
   - **What it does**:
     - **Turn (a needle)**: turns between **Angle when empty** and **Angle when full** (degrees, 0 = as drawn, clockwise is positive). Click the picture to set the point it turns around.
     - **Slide (a tape or a horizon)**: moves up and down or left and right (**Moves**), from **Moved when empty** to **Moved when full**. Both are in percent of the drawing's height (up and down) or width (left and right): 0 is where it is drawn, above 0 is down or right, below 0 is up or left.
     - **Fill (a bar)**: shows the part from one side (**Grows** from the left, bottom, right or top) up to the value.
     - **Show or hide (a warning)**: shown only while the value is between **Shown from** and **Shown up to**.
     - **Text (a readout)**: shows the text in **Shows**; values in braces, like `{sc.fuel}`, are filled in live (**Add a value** puts one in).
   - **Value**: the plugin value that moves the part, with **Value when empty** and **Value when full** (a value outside that range stops at the end). For a needle that jumps, or a dial whose marks are not evenly spaced, make a [calculated value](Profiles#calculated-values) with smoothing or a scaling curve and choose that here.
4. Use **Try it** to move every part by hand and check the result, then click **Save**.

**Moving parts** in the table opens the window again later. The label and small line of the key are still drawn on top of the overlay.

### A drawing across a whole gridded screen

A Gridded Display Screen can also have a picture and an overlay of its own, drawn across the whole screen behind its keys, e.g. a bar along the full length of the Loupedeck's left strip, or a big dial behind the 12 centre keys. Choose the screen under **Displays** in the list; it has **Background**, **Picture**, **Status picture** and **Gauge overlay**, but no label (its keys have their own).

The keys stay touch keys. A key whose background is black (the default) shows the screen's drawing behind its label; a key with its own background colour or picture covers its part of the screen.

### One element, two movements

An element can slide and turn at the same time: add it twice, once as **Slide** and once as **Turn**. It slides along its own up and down, and the point it turns around stays where it is. An element inside a group that moves goes along with the group.

An artificial horizon is made that way:

1. Draw sky, ground and the pitch lines as one group with the ID `horizon`, much bigger than the gauge, so that no edge shows when it moves. Put the horizon line in the middle of the gauge.
2. Put that group into another group and give the **outer** group a clip path, for example a circle: that is the window, and it stays still. A clip path on `horizon` itself would move along.
3. Draw the aircraft symbol after it, so it stays on top.
4. Add `horizon` as **Slide**, up and down, with the pitch. If 10 degrees are 20 % of the drawing's height, use -45 to 45 as the value and -90 % to 90 % as the move: nose up moves the horizon down.
5. Add `horizon` as **Turn** with the roll: -180 to 180 as the value, 180 to -180 as the angle, around the centre. A right bank turns the horizon to the left.

A finished drawing is in the project's repository: `samples/overlays/horizon.svg`. The game plugin must offer pitch and roll as values; not every game gives them out.

Drawings follow their values about 20 times a second, if the game and the device keep up. If the game itself sends its values less often, a [calculated value](Profiles#calculated-values) with some smoothing fills the gaps.

## 3. Change the drawing

In the **Moving parts** window, **Edit Drawing** opens the drawing in your SVG editor. Each time you save it there, the window takes the new drawing back and shows it straight away; **Save** keeps it in the profile.

- If you chose the drawing from a file in this session, that file is opened (and never overwritten). Otherwise the drawing is written to a file in the temp folder first.
- A part whose ID is no longer in the drawing stays in the list, marked **(not in the drawing)**. Pick its new ID under **Element**, or remove it.

Set the editor under **Tools > Settings > External Tools**:

- **Program**: the editor, e.g. `C:\Program Files\Inkscape\bin\inkscape.exe` (filled in for you when Inkscape is installed in its usual place). Leave it empty to use the program Windows opens `.svg` files with.
- **Arguments**: what the program gets; `%1` stands for the file. The default `"%1"` (the file in quotes) works for nearly every editor.
- **Test** opens a small test drawing to check that the editor gets the file.

Figma cannot open local files; use Inkscape, Illustrator or another desktop editor here.

## In the profile file

A face (see [Profile Format](Profile-Format#key-faces)) can hold an `overlay`. A whole Display Screen uses a face under the screen's name.

```json
"faces": {
  "KEY 1": {
    "overlay": {
      "svg": "<svg xmlns=\"http://www.w3.org/2000/svg\" ...>...</svg>",
      "parts": [
        { "element": "needle", "effect": "turn", "value": "sc.speed", "min": 0, "max": 300,
          "from": -135, "to": 135, "pivotX": 50, "pivotY": 50 },
        { "element": "bar", "effect": "fill", "value": "sc.fuel", "min": 0, "max": 100, "fillFrom": "bottom" },
        { "element": "tape", "effect": "slide", "value": "sc.heading", "min": 0, "max": 360,
          "axis": "horizontal", "from": 0, "to": -200 },
        { "element": "warning", "effect": "show", "value": "sc.fuel", "min": 0, "max": 10 },
        { "element": "value", "effect": "text", "text": "{sc.fuel}" }
      ]
    }
  }
}
```

- `svg`: the drawing itself, as text.
- `parts`: the moving parts, each with `element` (the ID) and `effect` (`turn`, `slide`, `fill`, `show` or `text`). An element can have several parts.
- `value`, `min`, `max`: the plugin value and the range from empty to full (for `show`: the range in which the part is shown). Default range 0 to 100.
- `from`, `to`: for `turn` the angles, default -135 and 135; for `slide` how far it is moved, in percent of the drawing's height or width, default -50 and 50.
- `axis`: the way a `slide` part moves, `vertical` (default) or `horizontal`.
- `pivotX`, `pivotY`: the point a `turn` part turns around, in percent of the drawing's width and height, default 50.
- `fillFrom`: `left` (default), `bottom`, `right` or `top`.
- `text`: the text of a `text` part, with values in braces.

While a part's value is not known (yet), a needle stays at its empty angle, a sliding part at its empty place, a bar stays empty and a show-or-hide part stays hidden. A readout with nothing in **Shows** keeps the drawing's own text. The app draws overlays with [Image32](https://github.com/AngusJohnson/Image32) (Boost Software Licence).
