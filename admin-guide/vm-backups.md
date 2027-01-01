---
title: VM Backups
audience: admin
---

# VM Backups

> Available in Muxon Enterprise (Nexus), for VMs on Proxmox VE.

A backup policy says when VMs are backed up, where to and for how long. Muxon sets up an ordinary backup job in Proxmox for each policy and cluster. Proxmox runs the jobs, so backups go on while Muxon is down, is being upgraded or has no license.

This page is about the VMs. For Muxon itself, see [Backup and DR](backup-and-dr.md).

## Recommended setup

A backup is only as safe as the place it is in. We recommend a [Proxmox Backup Server](https://pbs.proxmox.com/docs/) on its own machine:

1. Make a **namespace** of its own for each Proxmox cluster, for example `east`. Two clusters in one namespace mix their VM numbers.
2. Add it to Proxmox with a **token that cannot delete**: the role `DatastoreBackup` on the namespace. Somebody who takes over Proxmox or Muxon then cannot remove your backups.
3. Set up a **prune job** and a **garbage collection** on the backup server. They decide how long backups stay. Without them, the storage fills up.
4. Set up a **verify job** on the backup server, for example every week. Muxon shows its result next to each backup.
5. Keep a **second copy at another site**: a second backup server there that pulls from the first with a sync job.
6. If you turn on **encryption**, keep the key outside Proxmox too, for example in a password safe and on paper. Without the key nobody can restore, and Muxon cannot help.

NFS and CIFS storages work too, for example on a NAS. Every backup is then a full copy, and everybody who can write to the storage can delete the backups. Allow only the Proxmox nodes to mount the share.

Muxon refuses storages that would let you down: local ones, because they are lost with their node, and those that not every node of the cluster can use.

## Give Muxon the rights in Proxmox

An administrator account in Proxmox needs nothing more. A role of your own needs these rights:

| Right | On | For |
|---|---|---|
| `Sys.Modify` | `/` | Backup jobs. Proxmox has no smaller right for them |
| `VM.Backup` | `/vms` | Backing up and restoring |
| `VM.Allocate` | `/vms` | Restoring as a new VM |
| `Datastore.AllocateSpace` | `/storage/NAME` | Writing backups |
| `Datastore.Allocate` | `/storage/NAME` | Retention by Muxon, and deleting backups |

For example, on a node:

```bash
pveum role add MuxonBackup -privs "Sys.Modify VM.Backup"
pveum acl modify / -user muxon@pve -role MuxonBackup
```

A policy cannot be turned on while a right is missing. The form names it.

## Create a policy

In the system portal, open **Backups** and choose **New policy**.

- **When**: every few hours, every day or on days of the week. Each node follows its own clock, so set the same time zone on all nodes of a cluster. The page warns when they differ. Proxmox makes up for a run that a node missed while it was off.
- **How long**: see below.
- **Where**: one storage for each cluster. One policy, such as "Nightly", works on all your clusters this way.
- **Fleecing storage** (optional): a fast local storage. It keeps what a VM overwrites during a backup, so that a slow target does not slow down the VM.

Nodes back up one VM after the other. Policies that start at the same time wait for each other for up to 12 hours.

### Who deletes old backups

| | Muxon, by the numbers in the policy | The Proxmox Backup Server |
|---|---|---|
| Scheduled backups | Proxmox prunes after each backup | Your prune job on the server |
| Manual backups | Stay until their date, also when others are pruned | Follow the prune job |
| Backups of a deleted VM | Muxon deletes them after the days in the policy, 30 by default | Follow the prune job |
| Token in Proxmox | Has to be allowed to delete | Does not have to |

All policies with the same storage need the same choice.

When the policy decides, Proxmox prunes **all** unprotected backups of its VMs on that storage, also those that other jobs made. To keep older backups of a VM, mark them as protected in Proxmox before you give the VM a policy, or use another storage for the policy.

Choosing the server does not make a legal archive: an administrator of the backup server can still delete.

### Take over a job from Proxmox

**Managed in Proxmox** lists the jobs that somebody set up in Proxmox. Muxon never changes them, and marks VMs that such a job and a policy both back up. **Start a policy from it** fills in the form with the schedule, retention and storage of the job. Afterwards, remove the old job in Proxmox.

Do not change the jobs with "Managed by Muxon" in their comment. Muxon repairs them within 10 minutes and opens an alert.

## Let tenants use a policy

Open the tenant and choose **Backups**. A tenant has no backups until you do this.

- **Policies that this tenant can use**.
- **Policy of new VMs**. It also applies to VMs that you adopt or restore. Existing VMs keep what they have, unless you tick the box that also gives it to VMs without a policy.
- **VMs may have no backups**: whether users can turn backups off for a VM.
- **Manual backups per VM**: 5 by default.

| Permission | Allows | Built-in roles |
|---|---|---|
| `backup_policy:manage` | Policies and the rules of tenants | System administrator |
| `backup:read` | See the backups of the tenant's VMs | Tenant administrator, operator, user |
| `backup:create` | Back up a VM now | Tenant administrator, operator |
| `backup:manage` | Choose the policy of a VM, delete manual backups | Tenant administrator |
| `backup:restore` | Restore. As a new VM it needs `vm:create` too, and over a VM `vm:manage` | Tenant administrator |

A backup holds everything in a VM. Give `backup:restore` only to people who may see all of it.

A restored VM counts toward the quota, and [approval rules](approvals.md) hold it like any new VM. Users find out how to restore in [Back up and restore a VM](../user-guide/backups.md).

## Notice missing backups

Muxon looks at the backups on the storage, not at what a job reported. A VM is **Overdue** when a run was due more than 6 hours ago and no backup has come since. **Backups** shows the number of overdue VMs of each policy. Click it for the VMs and what Proxmox said.

You get an [alert](monitoring-and-logging.md) when VMs are overdue, when a storage cannot be read, and when somebody changed one of Muxon's jobs.

Muxon does not show tenants the backups of other VMs: those made before a VM was adopted, or of VMs outside Muxon. As an administrator, read them with `GET /api/v1/backup-clusters/{clusterId}/unassigned-backups`.

## Test a restore

A backup that nobody has restored is a hope. Every few months, and after every change to the setup:

1. Pick a VM that matters and restore its latest backup **as a new VM**, without a network card.
2. Start it, open its console and sign in.
3. Check that the application starts and that the newest data is from the time of the backup.
4. Write down how long it took. This is how long an outage lasts at least.
5. Delete the new VM.

## When the license ends

Backups go on, new VMs still get the policy of their tenant, old backups are still deleted, and users can still back up and restore. You cannot change policies and rules until you install a new license.

## Going back to Core

Core does not know about backup policies. The jobs stay in Proxmox and go on with the VMs that they have now. New VMs are not added.

Before you go back, delete the policies in Muxon if you do not want the jobs, or write down which VMs they cover. Afterwards, change or remove the jobs in Proxmox under **Datacenter > Backup**. Their comments say "Managed by Muxon". Manual backups are marked as protected and stay until you remove that mark in Proxmox.
