# NASRevival

We give older NAS devices a second life with Debian and Proxmox Backup Server.
Our two test systems each have a single ARM core and 512 MiB of RAM.

| Project | Start here if you want to… |
| --- | --- |
| [proxmox-backup](https://github.com/NASRevival/proxmox-backup) | Build PBS with optional armhf, DS213j or ARMv5TE armel support |
| [backup-builder](https://github.com/NASRevival/backup-builder) | Run Docker toolchains and QEMU tests |
| [ds213j](https://github.com/NASRevival/ds213j) | Build Debian, the board kernel and the SATA loader, or review the recovery procedure |
| [hs210](https://github.com/NASRevival/hs210) | Build native Debian armel, the Kirkwood kernel and a key-only SSH rescue environment for a QNAP HS-210 |

On the Synology DS213j we pulled backups onto a Btrfs RAID1 mirror and recovered
a Linux container on a separate host. The restored MQTT service answered
a local connection with external networking disabled.

On the QNAP HS-210 we backed up a running container directly from PVE.
The 13.63 GiB root archive restored in under 14 minutes. We checked
222,696 files and started all five expected Docker services offline.
See the [hardware test notes](https://github.com/NASRevival/hs210/blob/main/TESTS.md).

This experimental community project is independent of Proxmox, Synology
and QNAP. Keep a separate verified backup before trying it.
