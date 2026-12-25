# Troubleshooting

**The device says "(disconnected)".**
The app can't reach the device. Check the USB cable and make sure no other program uses the device. It reconnects by itself as soon as the device comes back.

**The device says "(stopped)".**
It was stopped with **Stop** in the main window. Double-click its profile in the tree, or right-click the device and choose **Upload**, to start it again.

**A device or profile in a cockpit says "(missing)", "(cannot be read)" or "(device not loaded)".**
The profile file was moved, deleted or damaged, or the plugin it needs is not installed or not accepted (Tools > Settings). Bring it back, or choose another profile in the tree. See [Cockpits](Cockpits#when-something-is-missing).

**The app closes right after it starts and mentions another program.**
The maker's software (for example WinWing SimAppPro) is running. Close it, then start the app again.

**A plugin asks for permission again.**
Its file has changed, for example after you installed a new version of it. Check that you trust where it came from, then allow it.

**A message says "Device not connected".**
The app could not connect to a device that is in use. The message says why, for example that the device is not plugged in or that its maker's program is still running. You see it when the log is hidden; while the app sits next to the clock, it comes as a Windows notification. If you do not have the device plugged in at the moment, untick it in the tree, or right-click it, choose **Settings** and turn off **Connect when the app starts or the device is ticked**.

**Where is the log?**
Turn it on in **Tools > Settings > General**: it is the table at the bottom of the main window, with date, time, level (Info, Warning, Error, Debug) and message. While a simulated device is selected, it shows by itself. Right-click it to copy rows. With **Write the log to a CSV file** the app also writes it to a file for Excel and other programs, one per day, in `%APPDATA%\ProjectMCDU360\logs`. The file can contain folder names of your PC, so have a look at it before you send it to someone.

**A plugin stopped working.**
Plugins run on their own. If one crashes or stops answering, the app shuts it down and keeps running. Restart the app to load it again. The log (turn it on in Tools > Settings > General) shows what happened.

**Windows says "Windows protected your PC".**
That is Windows SmartScreen. It shows this for programs it hasn't seen often yet. Choose **More info**, then **Run anyway**. How to check that your file is genuine: [Installation](Installation#if-windows-warns-you).

**My antivirus program warns about the setup.**
New setup files without a code signature sometimes trigger a false alarm. Every D-Verse setup is digitally signed for updates, and the D-Verse Installer and the app refuse anything that isn't. If in doubt, contact us before you allow it.

**A Generic Monitor screen does not show over my game.**
The game runs in exclusive full screen. Set it to borderless or windowed, or put the screen on another monitor. Also check that **Always on top** is ticked for the screen, and that **Hide Monitor Screens** is not ticked in the menu of the app's icon next to the clock.

**A Generic Monitor screen covers the app.**
Right-click the app's icon next to the clock and tick **Hide Monitor Screens**, then move the screen in the device's **Additional Settings**.

**Something else?**
Write to inweirdperil@gmail.com and describe what you did and what happened.
