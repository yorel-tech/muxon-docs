---
title: Placement Groups, Devices and CPU Types
audience: user
---

# Placement Groups, Devices and CPU Types

## Keep VMs apart or together

If one server fails, all its VMs stop. Put VMs that stand in for each other, such as two domain controllers or the members of a database cluster, into a placement group that keeps them on different servers.

The datacenter needs at least three servers. With two, a required group could not be followed while one of them is down. If you cannot create a group, ask your administrator how many servers there are.

1. Open **Placement groups** and choose **New group**.
2. Choose the rule: **Keep the VMs on different servers**, or **on one server** for VMs that send each other much data.
3. Choose how strict it is. **When possible** creates a VM also where the rule cannot be followed. **Always** refuses it.
4. Choose the group when you create a VM.

A VM can be in one group. To change it, choose **Change group** on the VM's page. The VM stays on its server, so the rule can be broken afterwards. The group and the VM then say **Rule not met**. To fix it, create the VM again in the group, or ask your administrator to move it.

If a server is removed later and fewer than three are left, your groups stay and still apply. You can rename them and put VMs in, but not change their rule or add another group.

## Use a USB device, a GPU or another CPU

If your administrator offers them, the **Compute** step of **Create VM** has:

- **Devices**: how many USB devices, such as license dongles, the VM gets, and how many your tenant has left. With Enterprise, also GPUs and other PCI devices.
- **CPU type** (Enterprise): the CPU that the VM sees. Keep the default unless your software needs a certain one.

If no server can run the VM, the form says why next to the field.

**To change the devices of an existing VM**, open its page and choose **Add device** under **USB and PCI devices**, or the bin next to a device.

| | USB device | GPU or other PCI device |
|---|---|---|
| While the VM runs | Yes | No, stop it first |
| Inside the VM | It appears like a device that is plugged in, and disappears at once when you remove it. Eject USB disks first | Install the driver |

The VM keeps its devices while it is stopped, so remove those that it no longer needs. A VM with a device cannot be suspended, and its snapshots have no memory. Going back to a snapshot does not change which devices it has.

- **The server has no free device:** your VM can only use devices of the server where it runs. Ask your administrator to move the VM.
- **The VM does not start because a device is missing:** the device is unplugged. Ask your administrator to plug it in, or remove it from the VM.
- **The VM does not find a GPU that you added:** some cards only work in a VM that was created with them. Create a new VM with the GPU.

## Blueprints

```yaml
placementGroups:
  db: {rule: apart, required: true}
resources:
  db:
    type: vm
    count: 3
    template: ubuntu-24.04
    profile: medium
    placementGroup: db
  ai:
    type: vm
    template: ubuntu-24.04
    profile: large
    cpuType: modern
    devices: [{type: l40s, count: 1}]
```

Each stack gets its own groups, and they are deleted with it. Placement groups need three servers. `cpuType` and `devices` with a PCI type need Muxon Enterprise, and USB types do not. `rule` is `apart` or `together`, and `required` is false unless you set it.

## Command line, Terraform and API

```bash
muxon placement-group create db --datacenter east --apart --required
muxon vm create db1 --datacenter east --compute-profile Small --disk 20 --placement-group db
muxon vm create ai --datacenter east --compute-profile Large --disk 100 --cpu-type modern --device l40s:1
muxon vm devices ai
muxon vm add-device ai license-key
muxon vm remove-device ai license-key
muxon placement-group add-vm db web --datacenter east
```

In Terraform, use the resource `muxon_placement_group`, and `placement_group_id`, `cpu_type` and `device` on a `muxon_vm`. Another CPU type replaces the VM. A change of the devices adds and removes them. Terraform does not stop the VM for a GPU, so stop it yourself first.

In the API, see `/api/v1/tenants/{tenantId}/datacenters/{datacenterId}/placement-groups` and `/hardware-types`, and `/api/v1/tenants/{tenantId}/vms/{vmId}/devices`. A VM that cannot be placed is refused with 422 and the code `PLACEMENT_IMPOSSIBLE`, and a new group in a datacenter that is too small with `PLACEMENT_GROUP_NEEDS_THREE_NODES`.
