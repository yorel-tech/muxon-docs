---
title: Manage a VM
audience: user
---

# Manage a VM

Operate existing VMs.

## Cover
- Start/stop/reboot
- Console/SSH access
- Resize/scale (if permitted)
- Snapshots and rollback

## See a VM's details and tasks

In **VMs**, click a VM, or choose **View details** in its actions. The page shows the VM's size,
disks, network, ISOs and history, and its latest tasks with the reason for any failure. Only system
administrators see the node that runs the VM, its ID on the hypervisor and the hypervisor's own
error messages. Other users see a short reason, and can ask a system administrator for the details.

While a task runs, the VM shows **Busy** with the name of the task, and actions that would change
the VM are off. When a task you started ends, a banner at the top says whether it completed or
failed. If several have ended, use **<** and **>** to go through them. The banner disappears after 10
seconds, unless you keep the pointer on it. The task stays in the VM's recent tasks.

### Using the API

`GET /api/v1/tenants/{tenantId}/vms/{vmId}` returns the task in progress as `current_task`, or null.
An action such as `detach-iso` returns the job's ID as `operation_id`. Follow it with
`GET /api/v1/tenants/{tenantId}/jobs/{operation_id}`, or list the VM's tasks with
`GET /api/v1/tenants/{tenantId}/jobs?entityId={vmId}`.

## Start, stop, restart or delete a VM

Use the buttons at the top of the VM's page, or the VM's actions in **VMs**. You see the ones that fit
the VM's status and that your role allows.

- **Start** runs a stopped VM. An expired VM needs a later expiry date first.
- **Stop** ends everything that runs on the VM and keeps its disks.
- **Restart** also helps when a VM shows **ERROR** after an action failed.
- **Delete** removes the VM with all its disks and snapshots. You cannot undo this, unless the VM has
  [backups](backups.md#get-back-a-deleted-vm). The VM stays in the list as **DELETED**.

Stop, Restart and Delete ask you to confirm. Save your work inside the VM first.

## Add or remove a USB device or GPU

See [Use a USB device, a GPU or another CPU](placement-groups.md#use-a-usb-device-a-gpu-or-another-cpu).

## Moves to another server

Your administrator can move a VM to another server, for example before maintenance. The VM keeps running, with its
disks and addresses, and pauses for a moment at the end, usually for less than a second. An open console closes, and you can
open it again. The VM's page shows the progress. If you stop, restart or delete the VM meanwhile, the move is cancelled.

If your software does not tolerate a pause, turn on **Do not move while running** on the VM's page, or in the **Compute**
step of **Create VM**. The VM then only moves while it is stopped. If a move is waiting, the page says so: the VM moves
when you next stop it, and starting it can take longer then. A restart does not move it. For a VM with a USB device or GPU
this is always on.

In the command line, use `muxon vm create --move-while-running=false` or
`muxon vm update NAME --move-while-running=false`. In Terraform, set `move_while_running = false` on a `muxon_vm`. In the
API and in [blueprints](blueprints.md#vm-fields), the field is `moveWhileRunning`.

## Back up and restore a VM (Enterprise)

See [Back Up and Restore a VM](backups.md).

## Give a VM an expiry date

Choose **Set expiry date** in the VM's actions, or pick a date when you create the VM. Muxon emails
whoever set the date 7 days before, 1 day before and when it has passed, if your installation can send
email. Then it stops the VM and keeps it with its disks. To use the VM again, choose **Change expiry
date**, pick a later date and start the VM.

A date on a stack counts for all its VMs, and replaces dates that they have. Set it when you create the
stack or deploy a blueprint, or choose **Set expiry date** on the stack's page.

In Enterprise, your administrator can set a default and a longest length, and limit how often a date can
be moved later. They can also have expired VMs deleted. The VM's page then shows when.

## Actions that a blueprint does not allow (Enterprise)

A VM from a [published blueprint](blueprints.md#published-blueprints-enterprise) can have actions turned off, such as
**Resize** or **Delete**. The VM's page names them. You can always start, stop and restart it, open its console and change
its expiry date.

## Requests that need approval (Enterprise)

Your administrator can set rules that hold large or expensive requests: new VMs, blueprints, resizes, added
disks and later expiry dates. The form then says why, offers a note for the approver, and its button reads
**Request approval**.

Nothing changes while a request waits. **My requests** shows what became of it, and you get an email, if your
installation can send email. An approved request is carried out at once, without a further step by you. You can
cancel a request while it waits. One that nobody decides about ends by itself, and you can send it again.
