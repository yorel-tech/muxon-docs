---
title: Backup and DR
audience: admin
---

# Backup and Disaster Recovery

This page covers the Muxon control plane of a Docker Compose install. Virtual machines and their disks live
on the hypervisor. In Muxon Enterprise, use [backup policies](vm-backups.md) for them. In Core, set up backup
jobs in Proxmox.

## Take a backup

In the install directory on the Muxon server:

```bash
./muxon.sh backup -o /mnt/backup/muxon/
```

One archive holds the Muxon and Keycloak databases, the secrets, certificates and settings, and the uploaded
images and content libraries. `--stop` stops Muxon while copying, and `--skip-content` leaves the uploaded
files out. With an external database, back that up yourself and add `--without-database`.

The archive contains every secret of the install. Store it where only administrators can read it, on another
machine.

Muxon keeps no schedule and removes no old archives. A nightly `cron` entry that keeps two weeks:

```
0 2 * * * cd /opt/muxon && ./muxon.sh backup -o /mnt/backup/muxon/ && find /mnt/backup/muxon -name 'muxon-backup-*.tar.gz' -mtime +14 -delete
```

## Restore

```bash
./muxon.sh restore /mnt/backup/muxon/muxon-backup-<time>.tar.gz
```

It replaces the install in the current directory, after saving what is there to `backups/`.

To recover a lost server, set up a server with Docker, unpack the install kit of the same version and run the
command above. Use the same host name or IP address, because sign-in is tied to it.

## Test your recovery

Restore a recent archive on a spare server from time to time. Disconnect it from the hypervisors first, or
use a copy of the network they cannot be reached from: the restored Muxon manages the same virtual machines
and backup jobs as the original.

The recovery point is the age of your last archive. Changes made on the hypervisor after it are not in Muxon
until you repeat or adopt them.

## Not covered yet

Three servers have a [backup command of their own](high-availability.md#back-up-and-restore), which also reads the
archives of this page.

The commands do not back up other Helm or appliance installs. For those, back up PostgreSQL (both databases) and
keep the secrets and the initial configuration with it.
