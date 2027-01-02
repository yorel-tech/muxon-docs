---
title: VM Placement, Devices and CPU Types
audience: admin
---

# VM Placement, Devices and CPU Types

Muxon chooses the server of each new VM itself, in the same way for Proxmox and libvirt. Proxmox needs no HA for this. Tenants can keep VMs apart or together with [placement groups](../user-guide/placement-groups.md) in every edition, if the datacenter has at least three servers. You can also offer them USB devices of the servers. In Muxon Enterprise (Nexus) you can set policies, and offer GPUs and CPU types.

## How Muxon chooses a server

A datacenter is one cluster of servers, and the user chooses the datacenter. Muxon then leaves out every server that:

- is down or does not answer,
- does not have the storage of the VM,
- has no [room for the VM](capacity.md),
- a policy, a placement group, the CPU type or a device rules out.

Of the others it takes the one with the most memory that is not given to a VM yet. Servers that are about equal are compared by virtual CPUs per core, then by number of VMs. VMs that Muxon does not manage count too. Servers with free GPUs are kept for VMs that need them, as long as another server has room.

**Rules decide where a VM is created, and where you can [move it](moving-vms.md). Muxon moves VMs by itself only with [automatic repair](moving-vms.md#automatic-repair-enterprise) of Enterprise.** If you move a VM in Proxmox, Muxon notices within a few minutes, counts it on its new server and [lists it if it breaks a rule](moving-vms.md#fix-vms-that-break-a-rule). If you put VMs under Proxmox HA yourself, Proxmox moves them without knowing the rules in Muxon.

## Use shared storage

With shared storage you can move a running VM to another server quickly, and start the VMs of a failed server elsewhere. With local disks, a move copies all the data. Use shared storage for production, as described in [Storage](storage.md#use-shared-storage-in-production).

## Set placement policies (Enterprise)

Open a datacenter and choose **Placement**.

1. Add a **host group**: a name for some of the servers.
2. Add a **policy**: which VMs it is for, and whether they run on the host group or stay off it.

| Setting | Meaning |
|---|---|
| Operating system, devices, tenants, templates | A VM must match every kind of condition that you use. Within one kind, one match is enough |
| Always | A new VM that finds no such server is refused |
| When possible | A new VM that finds no such server goes to another one |
| Keep all other VMs off this host group | Only VMs with such a policy may use these servers |

The form says how many VMs the policy applies to and how many of them are on other servers, before you save it. Those VMs stay where they are and are listed on top of the tab, where you can [fix them](moving-vms.md#fix-vms-that-break-a-rule). All policies that match a VM count together.

If a policy depends on the operating system, a user who creates a VM without a template has to name it.

### Example: Windows VMs on licensed servers

1. Add the host group `windows-licensed` with the servers that have a Windows Server Datacenter license.
2. Add a policy for the operating system **Windows** that runs **always** on `windows-licensed`.
3. If nothing else should run there, turn on **Keep all other VMs off this host group**.

### Example: keep other VMs off GPU servers

A VM that asks for a GPU goes to a server that has one without any policy. To keep these servers free of all other VMs, add a host group with them and an exclusive policy for the GPU device types.

## Offer USB devices

Use this for license dongles, smart card readers, serial adapters and other devices that are plugged in to a server. A device belongs to one VM, also while the VM is stopped, until the user removes it or deletes the VM.

1. In Proxmox, open **Datacenter**, **Resource Mappings**, and add a USB mapping for each device. **Two identical devices on one server need two mappings**, because Proxmox allows one USB device per server in a mapping. For a dongle that stays in one port, choose **Use USB Port**. To [move VMs](moving-vms.md) with such a device between servers, add the device of the other server to the same mapping. On libvirt, skip this step: Muxon finds devices by their vendor and product ID.
2. In Muxon, open the datacenter, choose **Placement**, **New device type**, and select the devices. Put the mappings of identical devices into one type. Tenants see the name and the description, such as `license-key`.
3. Open a tenant, **Datacenters**, **Edit limits**, and set how many devices its VMs can have together. Without a limit a tenant gets none.

Users can add and remove a USB device while the VM runs. A VM can have up to 14 of them.

**If a device is unplugged**, the tab says which one, on which server, and which VM has it. That VM does not start until you plug the device in again or the user removes it from the VM. Muxon looks every hour.

**Only offer devices that tenants may share.** Muxon cannot erase what a VM leaves on a device. Do not offer USB disks to more than one tenant. Somebody who controls a VM can also change the firmware of a device, which could then attack the next VM or the server.

On libvirt before version 12.1, Muxon cannot tell two identical USB devices on one server apart and refuses to attach them.

## Offer GPUs and other devices (Enterprise)

A device belongs to one VM, also while the VM is stopped, until the user removes it or deletes the VM. Sharing one GPU between VMs is not possible yet.

1. Prepare the servers for [PCI passthrough](https://pve.proxmox.com/wiki/PCI_Passthrough).
2. In Proxmox, open **Datacenter**, **Resource Mappings**, and add a PCI mapping for the card on every server that has one. Use one mapping for each model. On libvirt, skip this step: Muxon finds devices by their vendor and product ID.
3. In Muxon, open the datacenter, choose **Placement**, **New device type**, the kind **PCI**, and pick the devices. Tenants see the name and the description, so write what it is, such as `l40s` and "NVIDIA L40S, 48 GB".
4. Open a tenant, **Datacenters**, **Edit limits**, and set how many devices its VMs can have together. Without a limit a tenant gets none.

Users can add a GPU to an existing VM or remove it, but have to stop the VM first. What helps with cards that do not work:

- A VM that was created without a GPU has the older machine type `pc`, and Muxon does not change it, because the guest could lose its network settings. Most cards work in it. If one does not, create a new VM with the GPU from the start, which gets the type `q35` with PCI Express.
- Large GPUs often need UEFI firmware. Use an image or template that boots with UEFI.
- In a `q35` VM with more than four cards, the guest may not find a card after one before it was removed. This is a fault in Proxmox. Add another card, which fills the gap.

## Know what devices change

The tab shows for each server how many devices are in use, including by VMs outside Muxon. Muxon reads the mappings every hour.

An administrator account in Proxmox needs nothing more. A role of your own needs these rights, on `/mapping/usb` for USB devices and on `/mapping/pci` for GPUs and other PCI devices:

| Right | On | For |
|---|---|---|
| `Mapping.Audit` | `/mapping/usb`, `/mapping/pci` | Seeing the mappings |
| `Mapping.Use` | `/mapping/usb/NAME`, `/mapping/pci/NAME` | Giving the devices to VMs |

```bash
pveum role add MuxonDevices -privs "Mapping.Audit Mapping.Use"
pveum acl modify /mapping/usb -user muxon@pve -role MuxonDevices
pveum acl modify /mapping/pci -user muxon@pve -role MuxonDevices
```

What to know about VMs with a device:

- They cannot be suspended, and their snapshots have no memory.
- They cannot be moved to another server while they run. You can [move them when they are stopped](moving-vms.md#vms-that-must-not-move-while-they-run).
- With a PCI device, all their memory must be free on the server, because it cannot be shared. USB devices do not need this.
- An added device comes from the server where the VM is. If that server has no free one, Muxon refuses it. Stop the VM, [move it](moving-vms.md) to a server that has one, and let the user try again.
- Going back to a snapshot, or restoring a backup over the VM, keeps the devices that the VM has now.

## Offer CPU types (Enterprise)

A CPU type is a CPU model that a VM sees, together with what a server needs for it. Use it when your servers have different CPUs, or when software needs features such as AVX-512.

Choose **New CPU type** on the same tab. For the models `x86-64-v2` to `x86-64-v4`, Muxon fills in the features. For others, name them yourself. The list shows which servers fit.

| Model | Fits servers from about |
|---|---|
| `x86-64-v2-AES` | 2010 |
| `x86-64-v3` | 2015 |
| `x86-64-v4` | 2017, if they have AVX-512 |

One type can be the default of the datacenter for new VMs. Without one, Proxmox uses its oldest model, which is slow for encryption and which some current systems do not start on, so set a default. Existing VMs keep their CPU. VMs with nested virtualization always see the CPU of the server.

Compute profiles and blueprints can name a CPU type and devices, also USB devices in Core, so that users only pick a size.

## Who can do what

| Permission | Allows | Who has it at first |
|---|---|---|
| `placement_policy:read`, `placement_policy:manage` | See, or change, policies and host groups | System administrator |
| `hardware_type:read`, `hardware_type:manage` | See, or change, device types and CPU types | System administrator |
| `placement_group:manage` | Create [placement groups](../user-guide/placement-groups.md) | Tenant administrator, operator |
| `placement_group:read` | See them, and create VMs in them | Tenant administrator, operator, user |

Tenants never see servers or policies.

## When a VM is refused

The user reads which rule was the reason. System administrators also read the reason for each server, in the error and in the task.

| Reason | What helps |
|---|---|
| No free device | Remove the device from a VM that no longer needs it. Stopping that VM is not enough |
| No server for the CPU type | Check **Nodes that fit** |
| The placement group has a VM on every server | Another server, or a group with **When possible** |

## When the license ends

VMs keep running, and the rules that exist still apply to new VMs. You can see policies, host groups, PCI device types and CPU types, but not change them until you have a valid license. Placement groups and USB device types do not need one. If you go back to Core, VMs keep their GPUs, and users can remove them but not add more.

## Limits

- Placement groups need three servers in the cluster. Servers that are down count. Groups from before stay when a server is removed, and Muxon only refuses new ones.
- Rebalancing, maintenance mode and restarting VMs of a failed server on another one are not there yet.
- A VM that is restored from a backup as a new VM has no devices, and Muxon does not know its CPU type.
- Libvirt is experimental.
