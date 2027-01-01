---
title: Storage
audience: admin
---

# Storage

Manage storage backends and classes.

## Use shared storage in production

**Put the disks of production VMs on storage that every server of the cluster can reach.** Local disks are fine for tests, for a single server, and for VMs that you can rebuild at any time.

| | Shared storage | Local storage |
|---|---|---|
| A server fails | The VM's disks are still there, so it can be started on another server | The VM is down until the server is back, or until you restore a backup |
| Moving a running VM | Copies only its memory | Copies its whole disks over the network, which can take hours |
| Emptying a server for maintenance | Quick | Slow, or the VMs stay off during the work |
| Snapshots | Do not prevent a move on Proxmox | A running VM with snapshots cannot be moved |
| Speed | Depends on the network and the storage | Often faster, with no network in between |

Muxon does not move VMs itself yet. Today you move them in Proxmox, and Muxon follows. VMs that are on shared storage now will also be easier to move when Muxon can do it.

### Which storage

For Proxmox, these are common choices:

| Storage | Shared | Snapshots |
|---|---|---|
| Ceph (RBD) | Yes | Yes |
| NFS | Yes | Yes, with qcow2 disks |
| LVM on iSCSI or Fibre Channel | Yes, when it is set up as shared | Only since Proxmox VE 9, with volume chains |
| LVM-thin, such as `local-lvm` | No | Yes |
| Directory or ZFS on the server | No | Yes, a directory needs qcow2 disks |

The **Shared** option of a storage in Proxmox does not share anything. It only tells Proxmox that all servers already see the same content. See the [Proxmox storage documentation](https://pve.proxmox.com/wiki/Storage).

On libvirt, create a pool with the same name and the same path on every host, for example on an NFS share. Muxon can use pools that hold files, and copies images from the pool `default`, so that one has to be shared as well.

Shared storage has to survive a failure too, or all VMs stop at once. Use a redundant system and a network of its own with at least 10 Gbit/s. It does not replace [backups](vm-backups.md).

### Set it up

> **Warning:** Without a default storage class, a VM that names no class gets its disks on `local-lvm` on Proxmox, and in the pool `default` on libvirt. Adding a shared storage in Proxmox does not change that.

1. In Proxmox, add the storage for all nodes of the cluster, with the content type **Disk image**.
2. In Muxon, open **Storage** and create a storage class, or pick an existing one.
3. On the tab **Overrides**, choose the class, the provider type and the name of the storage. The name applies to all clusters of that type, so use the same one everywhere.
4. Open each tenant, **Datacenters**, **Edit settings**, and select the class.
5. Open the datacenter, **Settings**, **Edit**, and choose the class as the **Default storage class**. Muxon warns you if its storage is local to one server.
6. Create a test VM without choosing a class and check in Proxmox where its disk is.

Name the class so that users understand it, for example `shared-ssd`.

### Default storage class

The default is for new VMs that name no class, whether a user creates them, a blueprint does, or someone restores a backup as a new VM. The VM then has this class like any other, so it counts toward the limits and the price of the class.

- Existing VMs keep their class when you set or change the default.
- A tenant that may not use the default has to choose a class. Its VMs are refused otherwise.
- You cannot delete a class, or remove its storage, while it is a default.

With the API, send `{"defaultStorageClass": "shared-ssd"}` in `PATCH /api/v1/datacenters/{datacenterId}/settings`. An empty text removes it.

### Move existing VMs to shared storage

Changing a class does not move disks that exist. In Proxmox, open the VM, **Hardware**, select the disk, then **Disk Action** > **Move Storage**. This works while the VM runs. Muxon goes on counting the disk in its old class.

### ISOs

Muxon keeps uploaded ISOs and first-boot disks on the storage `local` of a server. Proxmox does not move a VM while such an ISO is attached, also when its disks are shared. Eject the install ISO once the system is installed.

## Cover
- Backing stores/pools per provider type
- Storage classes and performance tiers
- Snapshots/replication capabilities
- Capacity monitoring
