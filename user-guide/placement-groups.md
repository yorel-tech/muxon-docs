---
title: Placement Groups, GPUs and CPU Types
audience: user
---

# Placement Groups, GPUs and CPU Types

## Keep VMs apart or together

If one server fails, all its VMs stop. Put VMs that stand in for each other, such as two domain controllers or the members of a database cluster, into a placement group that keeps them on different servers.

The datacenter needs at least three servers. With two, a required group could not be followed while one of them is down. If you cannot create a group, ask your administrator how many servers there are.

1. Open **Placement groups** and choose **New group**.
2. Choose the rule: **Keep the VMs on different servers**, or **on one server** for VMs that send each other much data.
3. Choose how strict it is. **When possible** creates a VM also where the rule cannot be followed. **Always** refuses it.
4. Choose the group when you create a VM.

A VM can be in one group. To change it, choose **Change group** on the VM's page. The VM stays on its server, so the rule can be broken afterwards. The group and the VM then say **Rule not met**. To fix it, create the VM again in the group, or ask your administrator to move it.

If a server is removed later and fewer than three are left, your groups stay and still apply. You can rename them and put VMs in, but not change their rule or add another group.

## Use a GPU or another CPU (Enterprise)

If your administrator offers them, the **Compute** step of **Create VM** has:

- **CPU type**: the CPU that the VM sees. Keep the default unless your software needs a certain one.
- **Devices**: how many GPUs or other devices the VM gets, and how many your tenant has left.

The VM keeps its devices until it is deleted, also while it is stopped. Delete VMs that no longer need them. A VM with a device cannot be suspended, and its snapshots have no memory. You have to install the driver for the device inside the VM.

If no server can run the VM, the form says why next to the field.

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

Each stack gets its own groups, and they are deleted with it. Placement groups need three servers, and `cpuType` and `devices` need Muxon Enterprise. `rule` is `apart` or `together`, and `required` is false unless you set it.

## Command line, Terraform and API

```bash
muxon placement-group create db --datacenter east --apart --required
muxon vm create db1 --datacenter east --compute-profile Small --disk 20 --placement-group db
muxon vm create ai --datacenter east --compute-profile Large --disk 100 --cpu-type modern --device l40s:1
muxon placement-group add-vm db web --datacenter east
```

In Terraform, use the resource `muxon_placement_group`, and `placement_group_id`, `cpu_type` and `device` on a `muxon_vm`. Another CPU type or device replaces the VM.

In the API, see `/api/v1/tenants/{tenantId}/datacenters/{datacenterId}/placement-groups` and `/hardware-types`. A VM that cannot be placed is refused with 422 and the code `PLACEMENT_IMPOSSIBLE`, and a new group in a datacenter that is too small with `PLACEMENT_GROUP_NEEDS_THREE_NODES`.
