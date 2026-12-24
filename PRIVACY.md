# Privacy

Recline has no accounts, no analytics, no ads and no crash reporting. There is no Recline server:
your phone talks only to your own laptop, directly, over your Wi-Fi or your phone's hotspot.

## What goes over the network

- **Between your phone and your laptop**: your touchpad moves, typing, clipboard, files, the
  screen picture, the laptop's open apps, what's playing, its performance and battery readings, and
  commands. This stays on your local network and is encrypted. Your laptop
  accepts only phones you paired by scanning its QR code, and only on Wi-Fi networks you chose.
- **To YouTube**: when you search YouTube from the phone, the laptop sends that search to YouTube,
  just as a browser would.
- **To GitHub**: at most once a day the phone asks GitHub for the latest Recline version
  (github.com/Anandhu6969/recline). GitHub sees your phone's IP address, as with any web request.
  Nothing else is sent. Turn this off in the phone's Settings, under **App**.

## What is stored, and where

- **On the laptop**, in `%LOCALAPPDATA%\Recline`: your Recline settings, the pairing key, logs
  and the local network addresses of the last three phones that connected (so it can find them again).
  The logs record what Recline did (for example "volume set", "phone connected"), never what you
  typed, your clipboard, file names, window or media titles, or your PIN.
- **On the phone**: the laptops you paired with, their pairing keys and your app settings.
  If you turn on **Unlock** and choose **Remember with fingerprint**, your Windows PIN is stored
  encrypted with a key that only your fingerprint can use. Without that, the PIN is not stored.

## What the phone app may use

- **Camera**: only to scan the pairing QR code.
- **Fingerprint**: only to unlock a saved Windows PIN.
- **Notifications**: to show progress of file transfers.

## Exported logs

**Export logs** creates a file only when you ask for it, and you choose where to send it. Before it
is created, Wi-Fi names, IP and MAC addresses, the computer's name and your Windows user name are
removed.

## Removing your data

Uninstalling Recline from the laptop asks whether to delete its settings and logs. Uninstalling the
app from the phone deletes everything it stored.
