---
title: Back Up and Restore a VM
audience: user
---

# Back Up and Restore a VM

> Available in Muxon Enterprise (Nexus), if your administrator has set up backups for your tenant.

**VMs** shows how each VM is backed up, and the **Backups** section on the VM's page has the details:

| Status | Meaning |
|---|---|
| Backed up | The last scheduled backup worked |
| Waiting for the first backup | The VM has a policy, and its first run is still to come |
| Overdue | A scheduled backup did not happen. Tell your administrator |
| No backups | The VM has no backup policy |

What you can do depends on your role. By default, operators can back up a VM, and only tenant administrators can restore, choose a policy and delete backups.

## Choose a backup policy

A policy says when a VM is backed up and how long backups stay. Pick one when you create the VM, or choose **Change policy** later. Backups that exist stay when you change it.

## Back up now

Choose **Back up now**, for example before an update. The VM keeps running. The backup is deleted on the date that you pick, 30 days from now by default. In some setups the backup server decides instead, and the form says so.

A VM can have a limited number of manual backups, 5 by default. Scheduled backups cannot be deleted by hand.

A [snapshot](storage-operations.md) is faster to take and to go back to, but it is lost with the VM and its storage. Use a backup for anything that you would miss.

## Restore

Choose **Restore** next to a backup.

**As a new VM** changes nothing about the old one. Pick a name, a storage class and a network. Without a class, the VM gets the default of the datacenter. The network cards of the backup are not restored, and the new VM gets new MAC addresses. Inside, it is a copy: the same host name, accounts and keys. Change them before both run in one network. This matters most in a Windows domain. If you need only a few files, start the new VM, copy the files and delete it.

**Over this VM** goes back to the backup. Stop the VM first. You lose everything that changed on its disks since the backup, all its snapshots, and any disk that you added since. Muxon backs up the current state before, and does not restore if that fails. Turn this off only for a VM that is broken anyway. The VM keeps its name, network cards, policy and expiry date.

The size of the VM comes from the backup and has to fit your quota. A new VM can [need approval](manage-vm.md#requests-that-need-approval-enterprise).

## Get back a deleted VM

**Deleted VMs** lists VMs that were deleted and still have backups, with the date on which those are deleted. Restore one as a new VM before that date.

## Command line, Terraform and API

```bash
muxon backup policies
muxon backup list web
muxon backup create web --note "Before the update"
muxon backup restore BACKUP_ID --name web-restored --datacenter east
muxon backup restore-over web BACKUP_ID
muxon backup deleted-vms
```

In Terraform, set `backup_policy_id` on a `muxon_vm`, and find a policy by name with the data source `muxon_backup_policy`.

In the API, see `/api/v1/tenants/{tenantId}/vms/{vmId}/backups` and `/api/v1/tenants/{tenantId}/backups/{backupId}/restore`.
