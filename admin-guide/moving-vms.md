---
title: Move VMs to Another Server
audience: admin
---

# Move VMs to Another Server

System administrators can move a VM to another server of its datacenter, for example before they work on a server. A running VM keeps running and keeps its addresses. It pauses for a moment at the end, usually for less than a second. This works in every edition, on Proxmox and on libvirt.

Muxon uses the move of the hypervisor itself. It adds the choice of the server, so that the VM still follows its [placement rules](vm-placement.md) afterwards.

## Move a VM

1. Open the VM and choose **Actions**, **Move to another server**.
2. Choose the server. The recommended one is selected. A server that cannot be chosen has the reason next to it.
3. For a running VM, choose **Now, while it runs** or **When it is next stopped**.
4. Read how much disk is copied, and choose **Move now**.

The **Moves** tab of the datacenter lists waiting and running moves, and those of the last 90 days. Moves that someone made in the hypervisor are there too, as **Outside Muxon**. You can cancel waiting and running ones there. The VM then stays on its server.

```bash
muxon vm move-targets web            # which servers fit, and why the others do not
muxon vm move web --to pve2          # without --to, Muxon chooses the server
muxon vm move db --when-stopped      # waits until the VM is stopped for another reason
muxon vm moves --datacenter east
muxon vm cancel-move db
```

In the API, see `/api/v1/datacenters/{datacenterId}/vm-moves`. All of this needs the permission `datacenter:manage`. Terraform does not move VMs, and a VM that was moved shows no change in the plan.

## Which servers fit

- The server is up and meets every rule that must always be followed: storage, placement groups, policies, CPU type and devices. Nobody can skip such a rule. A rule for **When possible** can be broken, and the dialog says so.
- It has room for all the memory of the VM, counting the memory that other VMs were promised. If the datacenter does not allow memory overcommit, or has CPU limits or [guarantees](capacity.md), the server must stay within them too.
- For a running VM, its CPU has the features that the VM uses. A VM with nested virtualization, and on libvirt every VM without a CPU type, only moves between servers with the same kind of CPU.

## VMs that must not move while they run

Some software does not tolerate even a short pause, such as phone systems or some databases. The owner of such a VM can turn on **Do not move while running**, when creating the VM or later on its page. Administrators cannot skip this. They can only move the VM while it is stopped, or choose **When it is next stopped**.

Such a move waits until someone stops the VM. Muxon never stops a VM for a move, and a restart does not start it. If the VM is started during the move, it starts on the new server. If no server has room any more, the move fails and the VM can be started where it was.

A VM with a USB device or GPU never moves while it runs. It needs a free device of the same type on the new server. On Proxmox, a USB device also needs an entry for the new server in the same resource mapping. While a VM moves, its devices, disks and network cards cannot be changed.

## Fix VMs that break a rule

A VM can end up on a server that its rules exclude: someone moved it in Proxmox or with `virsh`, or a placement group, policy or CPU type was changed later. The **Placement** tab of the datacenter lists these VMs under **VMs that break a rule**, and shows their number. Core checks placement groups. Enterprise also checks policies and CPU types, for people who may see policies.

| State | Meaning |
|---|---|
| **Not compliant** | A rule is broken that must always be followed. After 5 minutes the alert **VM breaks a placement rule** opens. It closes by itself when the VM is right again |
| **Preference not met** | Only a rule for **When possible** is broken. There is no alert |

The list shows the cause. For a move in Proxmox it also names the user, as long as the task log of Proxmox has it and the account of Muxon may read it (`Sys.Audit`). When Proxmox HA moved the VM, this is `root@pam`.

1. Choose **Fix** in the row of the VM. To fix several, select them and choose **Fix selected**.
2. Read where each VM goes and how much disk is copied, and confirm.

Muxon moves each VM to the best server that meets its rules. Enterprise can also do this [by itself](#automatic-repair-enterprise). The row shows the progress and disappears when the VM is right. A VM that must not move while it runs moves when it is next stopped. If no server fits, the row says why. Of a placement group, only the VMs are listed that have to move so that the group is right again. Muxon picks stopped VMs and small ones first.

```bash
muxon vm noncompliant --datacenter east
muxon vm fix web db --datacenter east     # or --all
```

In the API, see `/api/v1/datacenters/{datacenterId}/noncompliant-vms`. The list needs `node:read`, and a fix needs `datacenter:manage`.

## Automatic repair (Enterprise)

Muxon can fix VMs that are **Not compliant** by itself. This is a setting of each datacenter, at the top of its **Placement** tab under **Automatic repair**. It is on for new datacenters. For datacenters from before this version it is off, so that an upgrade does not move VMs. Choose **Turn on** to start.

Muxon moves a VM 15 minutes after it breaks a rule, at any hour, and one VM at a time in each datacenter. The **Moves** tab shows these moves as **Muxon (automatic repair)**. A VM that must not move while it runs gets a move that waits until it is stopped.

Choose **Repair settings** to change this:

| Setting | Meaning | Default |
|---|---|---|
| **Repair broken rules without being asked** | Turns automatic repair on or off | On for new datacenters |
| **Also repair rules that hold when possible** | Also moves VMs with **Preference not met** | Off |
| **Copy local disks to another server** | Without it, VMs with local disks are only listed, and you fix them by hand | Off |
| **Pause** | Nothing is moved until the pause ends. **End the pause** ends it early | Not paused |

**Pause repair before you move VMs by hand**, for example to empty a server in Proxmox. Otherwise Muxon moves them back.

Muxon does not repair in these cases:

- A server of the datacenter is down, or Muxon has not read it for 5 minutes.
- A VM was moved outside Muxon again within 24 hours of its repair. It stays where it is for the rest of that time, and the alert **Automatic repair gave up on a VM** opens.
- Three repairs in a row failed. The alert **Automatic moves have stopped** opens. Find the reason on the **Moves** tab, then choose **Start again**.
- The license is read-only. Fixing by hand still works.

A repair move that you cancel is started again by the next repair. Pause repair or turn it off to keep the VM where it is.

In the API, see `/api/v1/datacenters/{datacenterId}/repair`. Reading needs `datacenter:read`, and changing needs `datacenter:manage`.

## When a move is refused

| Reason | What helps |
|---|---|
| An ISO or the first-boot disk is on local storage | Detach the ISO, or wait until the first boot is done |
| Snapshots that the storage cannot move | Delete the snapshots, or stop the VM where that is enough |
| Libvirt: the VM has a snapshot | Delete the snapshots |
| Libvirt: the VM is stopped and has local disks | Start the VM, or use shared storage |
| The VM is suspended | Resume or stop it |
| The VM is under Proxmox HA | Take it out of HA, or move it in Proxmox |
| The storage or network is missing on the other server | Add it there |
| Another task runs on the VM | Wait until it has ended |

If a move fails or is cancelled, the VM stays on its old server with its disks. If a user stops, restarts or deletes a VM while it moves, Muxon cancels the move first.

With [shared storage](storage.md#use-shared-storage-in-production) a move takes seconds to minutes. With local disks the whole disks are copied, which can take hours. Only one move at a time runs on each server, and a move that takes longer than 6 hours is cancelled.

| Setting of the orchestrator | Meaning | Default |
|---|---|---|
| `muxon.worker.moves-per-node` | Moves that run at the same time on one server | `1` |
| `muxon.worker.move-timeout-minutes` | When a move is cancelled | `360` |

## What Proxmox needs

The account of Muxon needs the right `VM.Migrate` on `/vms`. An administrator account has it. Without it, the check of the provider warns that only moving VMs does not work.

Proxmox sends the memory over its encrypted migration network. To use a network of its own, set **Migration Settings** in the options of the Proxmox datacenter.

### The tag and note of Muxon in Proxmox

Each VM that Muxon creates has the tag `muxon` in Proxmox, and a note that says not to move, change or delete it there. VMs from before an upgrade get both within a few minutes. Your own tags and notes stay. If you remove the tag or the note, Muxon does not add it again. VMs that you [adopted](datacenters.md#bring-existing-vms-into-muxon) get neither. If the options of the Proxmox datacenter restrict which tags users may set, add `muxon` to the allowed tags (`user-allow-list`), or the VMs only get the note.

On libvirt, the title and description of the VM say the same.

### Keep others from moving VMs in Proxmox

The note is only a warning. If someone moves a VM in Proxmox, Muxon notices within a few minutes and [lists it](#fix-vms-that-break-a-rule) if it breaks a rule. To prevent such moves, give other administrators a role without `VM.Migrate`:

```bash
pveum role add PVEOperator -privs "VM.Audit VM.Console VM.PowerMgmt VM.Backup Sys.Audit Datastore.Audit"
pveum acl modify / --users alice@pve --roles PVEOperator
```

For VMs of their own, outside Muxon, give them more rights on a resource pool with those VMs. A pool only adds rights, so nobody may have `VM.Migrate` on `/` who should not move the VMs of Muxon. The user `root@pam` can always move them.

## What libvirt needs

Libvirt is experimental.

- The hosts must be able to resolve and reach each other. QEMU sends memory and disks directly from host to host, on the TCP ports 49152 to 49215. Open them between the hosts only.
- **This traffic is not encrypted.** Use a separate network for it that no VM and no user can reach.
- Storage pools have the same name on each host.
