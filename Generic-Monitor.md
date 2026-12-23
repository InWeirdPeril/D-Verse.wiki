# Generic Monitor

Generic Monitor is a device plugin that turns any part of a Windows monitor into a display: a gauge next to the game, a strip of warnings on a second monitor, or a small USB monitor used as one big instrument. It needs no hardware of its own.

One Generic Monitor has eight screens, **Screen 1** to **Screen 8**. All of them are off until you switch them on.

## Set up a screen

1. Tick **Generic Monitor** in the tree of the main window.
2. Right-click it and choose **Device Settings**, then **Additional Settings**.
3. Choose a screen in the list and tick **Use this screen**.
4. Click **Choose Area**. A frame appears: drag it to where the screen should be, on any monitor, and drag its edges to change its size. The arrow keys move it by one pixel, Shift and an arrow key change its size. **Use Area** or Enter takes it.
   Or tick **Whole monitor** and choose the monitor.
5. Click **Save**. The screen appears right away.

| Setting | What it does |
| --- | --- |
| Opacity | 100 percent is solid; less lets what lies below shine through. |
| Always on top | Keeps the screen above other windows. |
| Mouse clicks go through | The mouse reaches the window below, as if the screen were not there. |
| Transparent background | What lies below shows wherever the profile sets no background colour for the screen: a gauge then floats over the game without a box around it. Gauges, texts and pictures stay as solid as they are. |
| Most redraws per second | How often the screen is redrawn at most. Lower it for large screens if the app needs too much processor time. |

What a screen shows is part of the profile, as for every other Display Screen: choose the screen under **Displays** in the profile editor and give it a label, a picture or a [gauge overlay](Gauge-Overlays).

The picture beside the list shows the selected screen in the middle, as large as fits, and your other screens in a row below it; click one of them to select it. With the profile or a page selected, and in the main window, all screens that are switched on share the space. A screen that is off is only in the picture while it is selected in the editor.

Its **Shown when** row says when the screen shows: **Always**, or only while conditions match, for example a warning strip that appears while the shields are down. The small button opens the same trigger window as for lamps. In the profile editor every screen always shows, so that you can change it.

## Virtual Areas: buttons on a screen

A Virtual Area is a part of a screen that works like a key: click it, or touch it on a touch screen.

1. Choose the screen in the profile editor, on the picture or under **Displays**.
2. Click **Add Area** below the picture. The new area belongs to the page shown.
3. Drag it to its place, and drag its lower right corner to change its size. With **Snap to grid** it goes to the lines of the grid. The **Left**, **Top**, **Width** and **Height** rows set the same in percent.
4. Set what it does and what it shows in the settings table, as for a key: an action, a label, a picture, a second picture while a condition matches, or a gauge.

- **Even grid** fills the screen with areas of the same size: set **Columns** and **Rows** and click **Fill**. Places that are taken stay as they are.
- **Duplicate** adds an area with the same size and settings, the bin takes the selected one away, and **Undo** takes back the last change to the areas themselves.
- **Page** decides where an area is there: on one page, or on every page (Ungrouped). An area that goes to another page can so change all the areas of a screen.
- With a black **Background** the screen shows through, for example when its picture has buttons drawn on it already.
- **Shown when** makes an area come and go. While it is gone it cannot be pressed.
- Only the areas take the mouse, also with **Mouse clicks go through** on; everywhere else the clicks reach the window below. The game keeps the keyboard, and a touch does not move the mouse.

## Good to know

- **Black counts as no background colour.** For a solid black screen, leave **Transparent background** off; for a dark one that is not see-through, pick a very dark grey.
- **Where a screen is belongs to your PC, what it shows belongs to the profile.** A profile from someone else never moves your screens.
- **When a monitor is unplugged**, its screens are hidden. They never jump to another monitor, and come back when the monitor does.
- **To switch all screens off**, right-click the device and choose **Stop**; **Upload** brings them back.
- **To get the screens out of the way for a moment**, right-click the app's icon next to the clock and tick **Hide Monitor Screens**. They show again when you untick it or start the app the next time.
- **More than eight screens:** right-click **Generic Monitor** in the tree and choose **Add Another**. The new one has its own screens, all off at first, and its own profile.
- Games must run in **windowed or borderless** mode. Nothing can be shown over a game in exclusive full screen; use a second monitor then.
