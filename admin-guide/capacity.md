---
title: Capacity, Overcommit and Guarantees
audience: admin
---

# Capacity, Overcommit and Guarantees

Open a datacenter and choose **Capacity** to see what its servers have, what VMs were given, and what you promised to tenants.

| Word | Meaning |
|---|---|
| Usable for VMs | The memory of the servers without what each keeps for itself |
| Given to VMs | The size of all VMs, also of stopped ones and of VMs outside Muxon |
| Limit | The most that a tenant can use. It is no promise |
| Guaranteed (Enterprise) | The part that is always there for a tenant |

Limits may add up to more than the servers have, because few tenants use everything at once. Muxon shows a warning and refuses nothing for it.

## Allow memory overcommit or not

Choose **Edit capacity**, or the same switch when you add a datacenter.

| Allow memory overcommit | What happens |
|---|---|
| Off, for new datacenters | A VM is refused when no server has enough memory that is not given out. A server cannot run out of memory because of its VMs |
| On, for datacenters from before this setting | Any number of VMs can be created, as in Proxmox itself. If they all use their memory at the same time, the server swaps or stops some of them |

Leave it off when people rely on the VMs. Turn it on for a lab, where most VMs do little.

If a datacenter is already over its memory when you turn overcommit off, all VMs keep running. You can start, stop, shrink and delete them. Only new and larger VMs are refused.

CPUs can always be shared. Busy VMs then get slower, but none of them stops.

**Memory that each server keeps** is for the hypervisor itself. The default is 5% and at least 2 GB. Set more if the servers use ZFS, whose cache often needs 8 GB or more.

## Set ratios and spare servers (Enterprise)

The same dialog has more settings:

| Setting | Recommended | Meaning |
|---|---|---|
| Memory ratio | No overcommit | How much memory VMs can have for each GB there is, up to 2. Empty for no limit |
| CPU ratio | 4, or 2 for databases | Virtual CPUs for each CPU thread, up to 16. Empty for no limit |
| Spare servers | 1 with three servers or more | Servers whose capacity stays free, so that the others have room when one fails. Muxon does not start the VMs of a failed server on another one yet |

## Guarantee capacity to a tenant (Enterprise)

Open the tenant, **Datacenters**, **Edit limits**. Set a limit, and how many percent of it are guaranteed. The form shows the amount and what can still be guaranteed.

| Guaranteed | Like in vCloud | Example with a limit of 100 GB |
|---|---|---|
| 0% | Pay as you go | Up to 100 GB while there is room |
| 50% | Flex, allocation pool | 50 GB are always there, and 50 GB more while there is room |
| 100% | Reservation pool | All 100 GB are always there, and no other tenant can take them |

Muxon never guarantees more than the servers have. A guarantee of memory needs a memory ratio, and the simplest is no overcommit.

### How VMs share the guarantee

Each VM gets the percentage of its tenant. With 50%, a VM with 16 GB has 8 GB guaranteed. Together the VMs cannot have more than the tenant has.

Users who may change a VM can give one more and another less, on the page of the VM or when they create it:

1. A tenant has 50 GB guaranteed. It raises its database VM from 8 GB to all of its 16 GB.
2. 34 GB are left for its other VMs.
3. If a new VM no longer finds its 50%, it is refused. The user sets its guarantee to 0, or lowers that of another VM.

### What a guarantee does

- **CPU:** when a server is busy, a guaranteed VM goes first. One guaranteed CPU is about the time of one CPU thread. CPU time that nobody uses is free for everyone.
- **Memory:** without overcommit, the memory of a VM is always there. Memory that is guaranteed to a tenant and not used yet stays free, and other tenants cannot use it.
- **Memory with a ratio above 1:** Proxmox takes memory back from other VMs when it gets tight. That works only if the guests cooperate, and Windows needs the [VirtIO balloon driver](https://pve.proxmox.com/wiki/Windows_VirtIO_Drivers) for it. So the recommendation is no overcommit. On libvirt, guaranteed memory and a ratio above 1 cannot be combined.

What it does not do:

- It does not promise exact CPU times. Leave some threads of each server without a guarantee.
- It is not for storage or network speed.
- A large VM needs its memory on one server. 50 GB that are free on three servers do not hold a VM with 32 GB. A spare server helps.

Muxon sets the values of the hypervisor (`cpuunits` and `balloon` on Proxmox) within a minute after a change, without a restart. In datacenters without guarantees it leaves them alone. Where you use guarantees, do not change these values by hand, because Muxon sets them again.

### When the servers no longer cover the guarantees

This can happen after you remove a server, or when VMs outside Muxon grow. VMs keep running, and the alert **The servers no longer cover the guarantees** says how much is missing. Add a server, or lower a guarantee.

## When a VM is refused

| Message | What helps |
|---|---|
| The datacenter has no room for a VM of this size | Delete or shrink VMs, add a server, or allow overcommit. Stopping VMs does not help |
| The tenant has less guaranteed left | Lower the guarantee of this or another VM, or raise that of the tenant |
| The servers cannot guarantee this much | Guarantee less, reduce the spare servers, or add a server |

## When the license ends

Guarantees and ratios stay as they are, and new VMs get the percentage of their tenant. You can lower or remove a guarantee, but not raise one until you have a valid license.

## Command line, Terraform and API

```bash
muxon datacenter capacity east
muxon datacenter set-capacity east --memory-overcommit=false
muxon datacenter guarantee east --tenant dev --cpu-percent 50 --memory-percent 50
muxon vm guarantee db1 --tenant dev --memory-mb 16384
```

In Terraform, `muxon_datacenter_grant` has `guaranteed_cpu_percent` and `guaranteed_memory_percent`, and `muxon_vm` has `guaranteed_cpus` and `guaranteed_memory_mb`. Changing them does not replace a VM.

| Request | Permission |
|---|---|
| `GET /api/v1/datacenters/{datacenterId}/capacity-summary` | `datacenter:read` |
| `PUT /api/v1/datacenters/{datacenterId}/settings` with `memoryOvercommitAllowed` and `hostMemoryMb` | `datacenter:edit` |
| `PUT /api/v1/datacenters/{datacenterId}/capacity-policy` (Enterprise) | `datacenter:manage` |
| `PUT /api/v1/tenants/{tenantId}/datacenters/{datacenterId}/guarantee` (Enterprise) | `datacenter:manage` |
| `PUT /api/v1/tenants/{tenantId}/vms/{vmId}/guarantee` (Enterprise) | `vm:manage` |
