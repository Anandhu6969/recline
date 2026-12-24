# Recline

Control your Windows laptop from your Android phone, from across the room.

Play and pause, change the volume, search YouTube, open and close apps, move the pointer, type, copy
between phone and laptop, send files both ways, view the laptop's screen, and sleep, restart or
shut down the laptop. Everything stays between your phone and your laptop: no account, no cloud,
no ads, no tracking.

<p>
  <img src="screenshots/home.png" width="250" alt="Home: what's playing, the laptop's performance, volume, open apps and favourites">
  <img src="screenshots/apps.png" width="250" alt="Apps: favourites, open apps and every app on the laptop">
  <img src="screenshots/touchpad.png" width="250" alt="Touchpad with shortcut keys">
</p>

## What you need

- An Android phone with Android 8.0 or newer.
- A Windows 10 (22H2) or Windows 11 laptop, 64-bit.
- Both on the same Wi-Fi network, or the laptop connected to your phone's hotspot.

## Install

Download both files from the [latest release](https://github.com/Anandhu6969/recline/releases/latest):
`Recline-Setup-<version>.exe` for the laptop and `Recline-<version>.apk` for the phone.

### On the laptop

1. Open `Recline-Setup-<version>.exe`.
2. Windows may show **"Windows protected your PC"**. Recline is new and not yet known to
   Windows, so this is expected. Click **More info**, then **Run anyway**.
3. Click **Yes** when Windows asks whether to allow changes. Setup needs this once, to add
   Recline to the Start menu and to let your phone reach it on your Wi-Fi.
4. Recline's setup window opens. Choose:
   - **Wi-Fi networks**: the networks where your phone may control this laptop, such as your home
     Wi-Fi or your phone's hotspot. Recline stays off on every other network (cafés, work).
   - **Folders**: the folders your phone may open. Files you send from your phone go to
     `Downloads\From Phone` unless you pick another folder.
   - **Extras** (optional, off unless you turn them on): **Unlock** types your Windows PIN from
     the phone, and **Wake** wakes the laptop from sleep.
5. A QR code appears. Keep it open for the next step.

### On the phone

1. Open `Recline-<version>.apk` from your phone's Downloads.
2. If Android asks, allow your browser or Files app to **install unknown apps**. This is how
   Android treats every app that does not come from the Play Store.
3. Open Recline, tap **Scan QR code** and point the camera at the code on the laptop.

That's it. From now on Recline starts by itself whenever the laptop is on one of your chosen
networks, and the phone finds it automatically.

## Using Recline

- **Home**: what's playing, play/pause, skip, volume (the phone's volume buttons work too), how
  busy the laptop is, your open apps and your favourites. Tap an open app to show it on the
  laptop, or swipe it up to close it.
- **Apps**: your favourites, the apps open now, VS Code projects and every app in the Start menu.
  Tap the star next to an app to add it to your favourites or remove it. Tap the X next to an open
  app to close it; if it asks about unsaved work, the phone tells you.
- **Touchpad**: move with one finger, tap to click, scroll with two fingers. The keyboard button
  types on the laptop as you type on the phone.
- **Files**: open, download and upload files in the folders you chose.
- **Screen**: see the laptop's main screen and control it with taps on the picture, or with the
  touchpad under it. Turn the phone sideways for a bigger picture.
- **Power**: hold to sleep, restart or shut down.

**More than one laptop?** Install Recline on each and scan each code. Tap the laptop's name at the
top of the phone app to switch between them.

**Changing settings later**: on the laptop, open **Recline** from the Start menu, or click the
"R" icon in the taskbar's corner. On the phone, open the **Settings** tab.

## Games and anti-cheat

Some games use anti-cheat that may treat remote input as cheating. While one of these games is
running, Recline switches off the touchpad, typing, screen view, and switching and closing windows
on its own, and switches them back on when you close the game. Volume, media, opening apps, files
and power keep working.

Out of the box this covers VALORANT, Fortnite, Apex Legends and Counter-Strike 2. To add another
game, start it, then open Recline's Settings on the laptop, choose **Game Mode** and
**Add a running game**.

## Updates

Recline checks this page for a new version at most once a day and shows a dot on the phone's
Settings tab when there is one. Turn this off in the phone's Settings, under **App**.

To update, download and install the new files the same way. Your settings and pairing are kept.
If the phone says **"Recline needs an update"**, the phone and the laptop are on versions that
don't work together: update the one it names.

## If something doesn't work

| What you see | What to do |
|---|---|
| The phone stays on "Looking for laptop" | Check that the laptop is on one of the Wi-Fi networks you chose (laptop: Recline, Wi-Fi networks). If it still isn't found, enter the laptop's address in the phone's Settings, under **Connection**. Click the "R" icon near the laptop's clock: its menu shows the address in brackets, like `(192.168.1.20)`. |
| Setup says Windows is hiding the Wi-Fi name | Windows needs location access to tell Recline the network's name: Windows Settings, Privacy & security, Location, turn on **Let desktop apps access your location**. |
| "Not accepted" on the phone | The laptop was reset or paired again. Tap **Pair again** and scan the new code (laptop: click the "R" icon near the clock, then **Pair phone**). |
| The touchpad does nothing in one window | That window runs as administrator, and Windows doesn't let normal apps control it. The same goes for "Do you want to allow changes" prompts, and for closing such a window from the phone. |
| Wake doesn't wake the laptop | Wake works only from sleep (not from shut down or hibernate) and only on laptops whose Wi-Fi stays on during sleep. Use **Test wake** in the phone's Settings to check. Some laptops switch Wi-Fi off during sleep on battery: try on the charger. |
| "Still locked. Wrong PIN?" | Windows didn't accept the PIN. Windows counts these tries like any wrong PIN. |
| Something else | In the phone's Settings, tap **Export logs** and attach the file to a [new issue](https://github.com/Anandhu6969/recline/issues). The logs never contain what you typed, your clipboard, file names, window titles or your PIN. |

## Uninstall

- **Laptop**: Windows Settings, Apps, Recline, Uninstall. This removes everything Recline added to
  Windows and asks before deleting your settings.
- **Phone**: press and hold Recline, then Uninstall.

## Checking your download

Each release lists a SHA-256 checksum for every file in `SHA256SUMS.txt`. To check the laptop file,
open PowerShell in your Downloads folder and run:

```
Get-FileHash .\Recline-Setup-<version>.exe
```

The result should match the line for that file.

## Privacy and terms

- [Privacy](PRIVACY.md): what Recline does with your data (in short: nothing leaves your devices).
- [Terms](LICENSE.md): Recline is free to use. All rights reserved.
- [Third-party software](THIRD-PARTY-NOTICES.md) included in Recline.
