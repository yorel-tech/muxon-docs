---
title: Datacenters
audience: admin
---

# Datacenters

Create and manage datacenters mapped to node clusters.

## Cover
- Linking node clusters to datacenters (one per cluster)
- Capacity definition (CPU/memory/storage)
- Settings policies
- Action links and permissions

To decide whether VMs may share memory, and to guarantee capacity to tenants, see [Capacity, Overcommit and Guarantees](capacity.md).

For production, use [shared storage](storage.md#use-shared-storage-in-production) instead of the local disks of
the servers.

To control which servers run which VMs, see [VM Placement](vm-placement.md).

## Bring existing VMs into Muxon

If your Proxmox cluster already runs VMs, you can give them to tenants without building them again.
Muxon calls this adopting a VM. You need to be a system administrator, and the datacenter must use
Proxmox.

1. Give the tenant access to the datacenter, if it has none yet.
2. In **Datacenters**, open the datacenter and choose the **Existing VMs** tab. It lists the VMs on
   Proxmox that Muxon does not manage. Templates and containers are left out.
3. Choose **Adopt** next to the VM, then choose the tenant. You can change the name that Muxon
   shows. If the tenant has storage limits by class, also choose the class that the VM's disks count
   toward.
4. Choose **Adopt VM**.

Nothing changes on Proxmox and the VM keeps running. The VM counts against the tenant's limits, so
Muxon refuses it when it does not fit.

> **Warning:** The tenant can then stop, change and delete the VM. Deleting it in Muxon also deletes
> the VM and its disks on Proxmox. Do not adopt the VM that Muxon itself runs on.

An adopted VM keeps its network settings from Proxmox. It is not on a Muxon subnet, so Muxon's
security groups and floating IPs do not apply to it.

Muxon can resize and remove only disks that are attached as SCSI disks on Proxmox, with `scsi0` as the
boot disk. Other disks of an adopted VM show **managed on the hypervisor**. Change those on Proxmox.

An adopted VM gets no expiry date, also when the tenant's rules give one to new VMs. You can set one
afterwards.

If **Adopt** is off, the reason is below the VM's name. Usually Proxmox is busy with the VM, for
example with a backup.

### Take an adopted VM out of Muxon

On the same tab, choose **Release** next to the adopted VM. The tenant no longer sees it, and the VM
stays on Proxmox as it is. VMs that Muxon created cannot be released.

### Using the API

| Request | What it does |
|---|---|
| `GET /api/v1/datacenters/{datacenterId}/unmanaged-vms` | Lists the VMs that Muxon does not manage |
| `POST /api/v1/datacenters/{datacenterId}/adopted-vms` | Adopts a VM. Send `externalId` (the Proxmox VM ID) and `tenantDatacenterGrantId` |
| `GET /api/v1/datacenters/{datacenterId}/adopted-vms` | Lists the adopted VMs |
| `DELETE /api/v1/datacenters/{datacenterId}/adopted-vms/{vmId}` | Releases a VM |
