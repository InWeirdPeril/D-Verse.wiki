# Cockpits

A cockpit is a complete setup of all your devices: which ones are in use, and which plugin and profile each of them has. Load a cockpit and everything changes at once, for example from your space sim to your flight sim.

## The tree

The tree on the left of the main window shows it all:

- **Cockpit:** the loaded one is bold and says "(loaded)".
- **Device:** the checkbox says whether the cockpit uses it.
- **Plugin:** the game plugins you have, and **Without plugin**.
- **Profile:** the dot marks the one the device uses.

Right-click a row for everything you can do with it. Entries that do not apply right now are greyed out.

The **Edit** menu has the same entries under **Device**, **Plugin** and **Profile**. They are about the row you selected and the rows above it: with a profile selected, **Device** is the device it belongs to. **Plugin** and **Profile** stay grey until you select a row of that kind or one below it.

## Loading a cockpit

Double-click it, press Enter, or choose **Load** in its menu. In the menu of the app's icon next to the clock, **Load Cockpit** lists them all, so you don't have to open the window.

Devices the cockpit does not use are turned off, the others get their profile. A device that already runs the right profile just runs on. The next time the app starts, it loads the cockpit you used last.

## Making cockpits

- **New** starts an empty one: tick its devices and choose their profiles.
- **Copy** starts with everything the selected cockpit has.
- **Rename** (F2) and **Delete** (Del) do what they say. Deleting a cockpit leaves your profiles and devices alone. The loaded cockpit cannot be deleted; load another one first.

You don't have to save anything: every change is kept straight away. In the loaded cockpit it also takes effect straight away. A cockpit that is not loaded can be prepared without touching your devices: tick its devices, and choose **Use for This Device** on a profile (or double-click it).

## When something is missing

If a device, plugin or profile of a cockpit is not there, the tree says so, for example "(missing)" or "(device not loaded)". Everything else still loads, and a device whose profile is missing runs without one. The choice stays in the cockpit, so it works again as soon as the missing part is back.

If you no longer want it, right-click the missing profile or device and choose **Remove**, or press Del. Only the entry in this cockpit goes, never a file, and it does not come back by itself. Choosing another profile for the device takes the missing one away too.

## Good to know

- Brightness, fonts, the connection and the places of monitor screens belong to the device, not to the cockpit: they are the same in all of them.
- When you delete a profile, the app names the cockpits that use it before you confirm.
- When you start this version for the first time, the devices and profiles you used so far become the cockpit **Default**.
- Each cockpit is a small file in `%APPDATA%\ProjectMCDU360\cockpits`.

Next: [Profiles](Profiles)
