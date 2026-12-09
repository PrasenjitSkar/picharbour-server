# PicHarbour server builds

Ready-to-run builds of the PicHarbour server. Your phone's photos are kept on
your own drive. Nothing is sent anywhere else.

## On a Windows computer

**Download page: https://prasenjitskar.github.io/picharbour-server/**

1. Download **[PicHarbour-for-Windows.exe](https://github.com/PrasenjitSkar/picharbour-server/releases/latest/download/PicHarbour-for-Windows.exe)**
   and open it. If Windows shows "Windows protected your PC", click
   **More info**, then **Run anyway**.
2. PicHarbour opens its setup window. Choose where photos go (the default is a
   `PicHarbour` folder in your user folder) and click **Set up**.
3. If Windows asks whether PicHarbour can use the network, click **Allow access**.
4. On your phone, open PicHarbour and go to Settings › Backup destination. It
   finds the computer on your Wi-Fi.

PicHarbour starts by itself when you sign in to Windows. Backups happen while
the computer is on and awake. It doesn't need admin rights and installs only
for you, in `%LOCALAPPDATA%\PicHarbour`, where you'll also find its log.

Open **PicHarbour** from the Start menu or the desktop to see the photos your
phones have backed up: a timeline of everything by day, or folder by folder,
for each person at home. Its window only opens on the computer itself.

To update, download the latest version and open it again: it offers to
update. To remove PicHarbour, use Settings › Remove in its window, or open the
download again. Your photos are kept either way.

## On a router

The PicHarbour Android app downloads the right build for your router and
installs it for you, from Settings › Backup destination. The router needs a
USB drive.

## Files in each release

| File | For |
| --- | --- |
| `PicHarbour-for-Windows.exe` | Windows 10 and 11, 64-bit (installs itself) |
| `picharbour-server-arm64` | 64-bit ARM (most current routers) |
| `picharbour-server-armv7` | 32-bit ARM |
| `picharbour-server-armv5` | older ARM |
| `picharbour-server-mips` | MIPS, big-endian (e.g. Qualcomm Atheros) |
| `picharbour-server-mipsle` | MIPS, little-endian (e.g. MediaTek) |
| `picharbour-server-amd64` | x86-64 Linux |
| `picharbour-install.sh` | the installer the app runs on the router |
| `manifest.json` | versions, sizes and SHA-256 checksums |
