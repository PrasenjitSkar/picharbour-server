# PicHarbour server builds

Ready-to-run builds of the PicHarbour server, for routers and other small
Linux devices with a USB drive. The PicHarbour Android app downloads the
right one for your router and installs it for you, from
Settings › Backup destination.

Each release has:

| File | For |
| --- | --- |
| `picharbour-server-arm64` | 64-bit ARM (most current routers) |
| `picharbour-server-armv7` | 32-bit ARM |
| `picharbour-server-armv5` | older ARM |
| `picharbour-server-mips` | MIPS, big-endian (e.g. Qualcomm Atheros) |
| `picharbour-server-mipsle` | MIPS, little-endian (e.g. MediaTek) |
| `picharbour-server-amd64` | x86-64 |
| `picharbour-install.sh` | the installer the app runs on the router |
| `manifest.json` | versions, sizes and SHA-256 checksums |

The server keeps your photos on your own drive. Nothing is sent anywhere else.
