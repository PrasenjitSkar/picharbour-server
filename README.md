# PicHarbour server builds

Ready-to-run builds of the PicHarbour server, which keeps the photos and videos
from your iPhone, iPad or Android phone on your own drive. They go straight from
your phone to your server. We never get them and can't see them.

The app uses an online account for signing in, and can save your server's
address online so your devices can find it away from home. The
[privacy policy](https://picharbour.web.app/privacy) explains what is saved and why.

The phone app is in early testing. On iPhone and iPad, install it through
[TestFlight](https://testflight.apple.com/join/aFmJPqS8); places are limited. Android is
by invitation: email probabledev@gmail.com.

## On a Windows computer

**Download page: https://prasenjitskar.github.io/picharbour-server/**

1. Download **[PicHarbour-for-Windows.exe](https://github.com/PrasenjitSkar/picharbour-server/releases/latest/download/PicHarbour-for-Windows.exe)**
   and open it. If Windows shows "Windows protected your PC", click
   **More info**, then **Run anyway**.
2. PicHarbour opens its setup window. Choose where photos go (the default is a
   `PicHarbour` folder in your user folder) and click **Set up**.
3. If Windows asks whether PicHarbour can use the network, click **Allow access**.
4. On your phone or iPad, open PicHarbour, sign in and tap **Set up backups**.
   It finds the computer on your Wi-Fi.

PicHarbour starts by itself when you sign in to Windows. Backups happen while
the computer is on and awake. It doesn't need admin rights and installs only
for you, in `%LOCALAPPDATA%\PicHarbour`, where you'll also find its log.

Open **PicHarbour** from the Start menu or the desktop to see the photos your
phones have backed up: a timeline of everything by day, or folder by folder,
for each person at home. Its window only opens on the computer itself.

To update, download the latest version and open it again: it offers to
update. To remove PicHarbour, use Settings › Remove in its window, or open the
download again. Your photos are kept either way.

## On a Mac

For Apple silicon and Intel Macs, macOS 12 or later. The app is signed, and checked by Apple.

1. Download **[PicHarbour-for-Mac.zip](https://github.com/PrasenjitSkar/picharbour-server/releases/latest/download/PicHarbour-for-Mac.zip)**
   and open PicHarbour from your Downloads folder. When your Mac asks whether to
   open an app downloaded from the internet, click **Open**.
2. Choose where photos go (the default is a `PicHarbour` folder in Pictures) and
   click **Set up**. If your Mac asks whether PicHarbour can accept incoming
   network connections, click **Allow**.
3. On your phone or iPad, open PicHarbour, sign in and tap **Set up backups**.

PicHarbour copies itself to the Applications folder in your home folder and starts
when you log in. Backups happen while the Mac is on and awake. Updating and removing
work as on Windows.

Prefer Terminal? This installs the same app:

```
curl -fsSL https://github.com/PrasenjitSkar/picharbour-server/releases/latest/download/picharbour-mac.sh | sh
```

## On a router

The PicHarbour app downloads the right build for your router and
installs it for you, from **Set up backups**. The router needs a
USB drive.

## Files in each release

| File | For |
| --- | --- |
| `PicHarbour-for-Windows.exe` | Windows 10 and 11, 64-bit (installs itself) |
| `PicHarbour-for-Mac.zip` | Mac, Apple silicon and Intel (installs itself) |
| `picharbour-mac.sh` | installs the Mac app from Terminal |
| `picharbour-server-arm64` | 64-bit ARM (most current routers) |
| `picharbour-server-armv7` | 32-bit ARM |
| `picharbour-server-armv5` | older ARM |
| `picharbour-server-mips` | MIPS, big-endian (e.g. Qualcomm Atheros) |
| `picharbour-server-mipsle` | MIPS, little-endian (e.g. MediaTek) |
| `picharbour-server-amd64` | x86-64 Linux |
| `picharbour-install.sh` | the installer the app runs on the router |
| `manifest.json` | versions, sizes and SHA-256 checksums |
