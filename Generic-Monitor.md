# Generic Monitor

Generic Monitor is a device plugin that turns any part of a Windows monitor into a display: a gauge next to the game, a strip of warnings on a second monitor, or a small USB monitor used as one big instrument. It needs no hardware of its own.

One Generic Monitor has eight screens, **Screen 1** to **Screen 8**. All of them are off until you switch them on.

## Set up a screen

1. Tick **Generic Monitor** in the device list of the main window.
2. Click the small **...** button next to the list, then **Additional Settings**.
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

## Good to know

- **Black counts as no background colour.** For a solid black screen, leave **Transparent background** off; for a dark one that is not see-through, pick a very dark grey.
- **Where a screen is belongs to your PC, what it shows belongs to the profile.** A profile from someone else never moves your screens.
- **When a monitor is unplugged**, its screens are hidden. They never jump to another monitor, and come back when the monitor does.
- **To switch all screens off**, press **Stop** in the main window; **Upload** brings them back.
- **To get the screens out of the way for a moment**, right-click the app's icon next to the clock and tick **Hide Monitor Screens**. They show again when you untick it or start the app the next time.
- **More than eight screens:** choose **Device > Add Another Generic Monitor**. The new one has its own screens, all off at first, and its own profile.
- Games must run in **windowed or borderless** mode. Nothing can be shown over a game in exclusive full screen; use a second monitor then.
