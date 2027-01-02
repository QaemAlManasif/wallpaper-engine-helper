# Set up Wallpaper Engine Connect with the Wallpaper Engine Helper

> There is also a guide on our site: **[requostore.com/guides/wallpaper-engine-widget-setup](https://requostore.com/guides/wallpaper-engine-widget-setup)**.

Wallpaper Engine Connect puts your Wallpaper Engine library on the XENEON EDGE: browse every wallpaper with its preview, see what plays on each monitor, and change it with a tap. The widget needs the Wallpaper Engine Helper, a free app for your PC. It reads your library and runs Wallpaper Engine's own commands for the widget. It never changes Wallpaper Engine's files.

Widgets you imported before the helpers came out may still say **Qaem Hub** in their messages; they mean this helper.

## Before you start

> **What you need**
>
> - **A CORSAIR XENEON EDGE with iCUE 5.45 or newer, on Windows.**
> - **Wallpaper Engine** from Steam, on this PC.
> - **The Wallpaper Engine Helper**, Requo's free helper app. Step 1 installs it.

## Step 1: Install the Wallpaper Engine Helper

1. **If Qaem Hub is installed, uninstall it first:** Settings > Apps > Installed apps > Qaem Hub > Uninstall. Do the same for a "… Module" app from qaemdev.com. The installer refuses to run while either is installed.
2. Download the latest **Wallpaper Engine Helper** installer (`.msi`) from [Releases](https://github.com/QaemAlManasif/wallpaper-engine-helper/releases/latest).
3. Open the downloaded file. It installs for your Windows account only: no administrator rights and no restart.

> **Expect a SmartScreen warning**
>
> The installer isn't code-signed yet, so Windows may say **Windows protected your PC**. Choose **More info**, then **Run anyway**. Each release lists the file's SHA-256, so you can check you got the file published there.

The helper starts with Windows and runs in the background, with no window and no tray icon: open **Wallpaper Engine Helper** from the Start menu to see whether it's running, or quit it.

If you used Wallpaper Engine Connect before, your settings carry over: they live in `%LOCALAPPDATA%\QaemHub\data\wallpaper-engine`, and the helper uses the same folder.

## Step 2: Get and import the widget

1. Get the `.icuewidget` file from Wallpaper Engine Connect's listing on the Elgato Marketplace.
2. Double-click the file. iCUE picks it up and imports it.
3. If nothing happens, open iCUE, go to the **Widgets** panel for your EDGE, use the **+** button and choose the file.

## Step 3: Place it and pick its Widget type

Drag **Wallpaper Engine Connect** onto a screen area of your EDGE. In the widget's settings beside the layout, pick a **Widget type**: **Everything**, **Library**, **Now showing** or **Controls**.

Add the widget more than once to give each copy its own job. Each copy has its own settings, including text size and colors, and can follow one monitor. Favorites are shared.

## Step 4: Let iCUE reach the helper

The Wallpaper Engine Helper holds no passwords or keys, so it lets the widget straight in: there's nothing to allow in the helper.

> **iCUE 5.51 and newer**
>
> If iCUE asks, allow the widget to reach `127.0.0.1` under **Settings → Widget Access** in iCUE. That's the Wallpaper Engine Helper on your own PC.

If Wallpaper Engine isn't running, the widget says so and can start it for you.

## Good to know

- **Apply anywhere.** Apply a wallpaper to one monitor or to all of them. **Undo** puts the previous one back.
- **Random and Next** pick a different wallpaper for each monitor, or move on through the list or a Wallpaper Engine playlist.
- **Paused and muted.** Wallpaper Engine doesn't report whether it's paused or muted, so those buttons show the last command sent from the widget.

## Troubleshooting

### Another program uses the helper's port

On some PCs another program holds port 57100, for example ASUS GlideX. Install Wallpaper Engine Helper 1.1.2 or newer and Wallpaper Engine Connect 1.0.1 or newer: the helper then takes port 47110 or 41110, and the widget finds it there. While updating, iCUE lists three localhost addresses. Leave them on: they are the helper on your own PC.

### "Qaem Hub isn't running"

The Wallpaper Engine Helper isn't running. Open **Wallpaper Engine Helper** from the Start menu to start it. If it isn't installed, install it as in Step 1.

### "Turn on Wallpaper Engine in Qaem Hub"

The widget can't find the Wallpaper Engine Helper. Install it as in Step 1, or open it from the Start menu if it's installed but not running.

### "Update Qaem Hub"

Your Wallpaper Engine Helper is older than the widget. Download the newest installer from [Releases](https://github.com/QaemAlManasif/wallpaper-engine-helper/releases/latest) and run it.

### "Wallpaper Engine isn't running."

Start Wallpaper Engine from Steam, or from the widget.

### "Wallpaper Engine isn't installed"

The helper couldn't find Wallpaper Engine on this PC. Install it from Steam and open it once.

Wallpaper Engine Connect is not affiliated with or endorsed by Wallpaper Engine or its developers.
