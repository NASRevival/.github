# NASRevival

We give older NAS devices a second life with Debian and Proxmox Backup Server.
Our first target is a Synology DS213j with a single ARMv7 core and 512 MiB of RAM.

| Project | Start here if you want to… |
| --- | --- |
| [proxmox-backup](https://github.com/NASRevival/proxmox-backup) | Build PBS with optional 32-bit ARM support or the DS213j profile |
| [backup-builder](https://github.com/NASRevival/backup-builder) | Run Docker toolchains and QEMU tests |
| [ds213j](https://github.com/NASRevival/ds213j) | Build Debian, the board kernel and the SATA loader, or review the recovery procedure |

On our test NAS we pulled backups onto a Btrfs RAID1 mirror and recovered
a Linux container on a separate host. The restored MQTT service answered
a local connection with external networking disabled.

This is an independent community project. It is experimental and unaffiliated
with Proxmox or Synology. Keep a separate verified backup before trying it.
