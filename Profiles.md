# Profiles

A profile is one complete setup for a device: its pages, what every key does and, if you like, its own look.

## Kinds of profiles

- **Plugin profiles** come with a plugin. You can use them as they are.
- **Modified profiles** are your own copy of a plugin profile. The app makes the copy as soon as you save a change, so the original stays untouched.
- **Custom profiles** are profiles you start from scratch with **New Profile** (right-click a plugin in the tree).

Every profile belongs to one plugin (or to *Without plugin*) and only uses that plugin's actions and values.

## Editing a profile

Right-click a profile in the tree and choose **Edit**. Next to the device picture, **Pages and controls** lists the profile and each page. Under a page you find what is set for that page alone, sorted into **Keys** and **Dials** (the keys next to the screen, and the keys and dials whose **Page** is that page) and **Opens this page**: every key that goes to that page, and where it is set. **Ungrouped** holds the keys and dials whose **Page** is **Ungrouped (every page)**, and all lamps (they are set for the whole profile). **Displays** lists the screens, each with its parts: the rows of a text screen, or the Virtual Areas of a [Generic Monitor](Generic-Monitor#virtual-areas-buttons-on-a-screen) screen. **Disabled** lists what is switched off in the layout. Choose one there, or click it on the picture. To give a page or a control a name of your own, press F2 on it (or click it again), or use its **Name** row; the device's name stays in brackets. Its settings appear under **Settings**, one row each, and only the rows that apply; point at a setting to read what it does.

- **Profile** holds the name, author, description, the plugin it belongs to, the start page and the [calculated values](#calculated-values).
- A **page** holds its title, its place in the list and whether it is the start page. The small buttons above the list add (+), delete (−), move (▲ ▼) pages and make the page shown the start page (★).

Choose what a key does in **What it does**:

| Mode | What the key does |
|---|---|
| Normal | The app does nothing; the game sees the key as a plain button of the device. The plugin still hears about it. |
| Keyboard | Presses a key or key combination. Type it, or click the small button in its row and simply press it. |
| Go to page | Switches to another page of the profile. |
| Back | Returns to the page you came from. |
| Plugin action | Runs one of the plugin's actions, for example lowering the landing gear. The drop-down shows the actions of the profile's plugin and of its ticked [extensions](Game-Plugins#extensions); type the start of a name to jump to it. |

**When held** adds something for holding the key down:

- **Repeat the action**: after a moment the action runs again and again until you let go, for example to turn a volume up. This works for key taps and plugin actions.
- **Another action (long press)**: holding the key runs a second action. The normal one then runs when you let go early, so a key can do two things.

**Starts after** and **Repeats every** set the times.

**Letting go does** adds an action for the moment you let the key go, for example to close what the press opened.

**Turning fast does** gives a knob a second action for fast turns: steps that follow each other within **Fast is under** run it instead of the normal one. For example, turn slowly for single steps and fast for steps of ten, if the game has a key or action for that. If normal turns count as fast, make the time shorter; if fast turns are missed, make it longer.

**Works when** makes a key work only while conditions match, for example the landing gear key only below a certain speed. The small button in its row opens the same window as for lamps. While the conditions do not match, the key does nothing. Without a condition it always works.

Check the rules of your game before you use repeats: some online games do not allow one key press to do several actions.

Keys next to the screen are set per page. All other keys are set once for the whole profile. Knobs get an action for turning right, turning left and pushing.

Click a row of a text screen, or choose it under **Displays**, to set its text for the page shown: a **Left**, a **Centre** and a **Right** part, its colour and small or big text. **Add a value** puts a plugin value at the end of the part chosen in **Add it to**. Below the picture, **Add Row** goes to the next row without text, **Duplicate** copies the selected row there and the bin clears it. That is how devices without keys next to the screen, such as the ICP, get their screen filled. The page title and the labels of the keys next to the screen show up there too and are the same text.

Keys on a touch screen, such as the keys of a Loupedeck Live, show a face: a label, a small line, a text and a background colour, also with plugin values. Its **Page** row decides where the key works: **Ungrouped (every page)**, or one page; then it shows and works only on that page and is blank on the others. Its action and face move along with it. A face can show a picture too: in **Picture**, choose **Choose a picture file** (PNG or JPG). The picture is made the key's size and kept in the profile. **Picture size** fits all of it in or fills the key, and **Label position** puts the text in the middle, at the top, at the bottom, or hides it. A **Status picture** replaces the picture while its trigger matches, for example a red picture while the shields are down; the small button in its **Shown when** row opens the same trigger window as for lamps. Lamps that can light in any colour get an on and an off colour.

Lamps and segment displays (rows of digits, such as a transponder code) are set once for the whole profile too. A lamp is off, on, or **lit by a trigger**: the small button in its **Conditions** row opens a window where you say when it lights (plugin values, the on/off state of keys next to the screen, or the page shown); **Save** keeps the conditions, **Close** leaves them as they were. Click a display to choose what it shows: fixed text or a plugin value, and how numbers look (digits used, decimals, sign, leading zeros, and what to show while the value is missing). The picture shows the result live.

## Calculated values

A profile can work out values of its own from the plugin's values. Choose **Profile** in the list and click the small button in the **Calculated values** row. Add a value, give it a name, and set:

- **Formula**: for example `{ship.speed} * 3.6` to show km/h instead of m/s. **Add a value** puts a plugin value in. **Now** shows the result live, or what is wrong with the formula.
- **Scaling curve**: turns the result into another number by points, for example `0=0; 50=20; 100=100` for a dial whose lower half is squeezed together.
- **Smoothing (ms)**: how long a change takes to arrive, so a needle glides instead of jumping. 0 shows changes at once.
- **Goes round**: for headings and angles, so smoothing takes the short way from 359 to 1.
- **Decimals in texts**: how many digits after the point a text shows.

**Save** keeps the values, **Close** leaves them as they were.

Calculated values are then in every list of values, under **Calculated**: for labels, displays, gauges, lamps and conditions. All functions are listed under [Profile Format](Profile-Format#calculated-values).

## Changing the look

**Layout** (right-click a profile) lets you move and resize the screen, keys and knobs of a profile, change their captions and pick another picture, for example a photo of your own device. A profile keeps its own layout for each kind of device, so changing it for one device never moves anything on another. Touch keys sit on their cell of the screen: to move them, move the screen. Set **Disabled** to **Yes** to switch off a key, knob, lamp or screen you don't use: it moves to **Disabled** in the list, disappears from the picture and the profile editor (which lists it under **Disabled**, with its settings kept), and does nothing on the device. **Reset Layout** goes back to the original. **Save** stores the layout and closes the window; **Close** closes it and asks first if something changed.

## Backups

When you save, the previous version of the profile is kept in the `backups` folder next to your profiles, with the date and time in its name. You can turn this off in **Tools > Settings > Profiles**.

## Sharing profiles

Profiles are small files. Copy them into the profile folder shown in **Tools > Settings > Profiles** and choose **Tools > Reload Profiles**.
