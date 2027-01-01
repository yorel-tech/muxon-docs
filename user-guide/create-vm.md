---
title: Create a VM
audience: user
---

# Create a VM

UI and API steps for provisioning VMs.

## Cover
- Wizard steps: provider → node cluster → name/description → capacity → settings
- Selecting VM classes, images/templates
- Network and storage selection
- Request/response examples (UI + cURL)

For a production VM, use a **storage class** on shared storage. Your administrator can tell you which one that
is. If the form shows **Default (NAME)**, disks without a class get that one. Otherwise choose one, because the
disks may be on a single server, and the VM is down when that server fails.

To keep VMs on different servers, or to use a USB device or a GPU, see [Placement groups](placement-groups.md).

## Install from an ISO

Upload the installer ISO to a content library, then in **Create VM** open **Template & ISOs**, turn
on **Install from ISO** and pick it. The VM gets an empty disk. It boots the installer until an
operating system is on the disk, and boots from the disk after that.

Without an answer file, complete the installer in the VM console. When it has finished, choose
**Eject install ISO** from the VM's actions if you no longer want the ISO attached.

## Unattended install with an answer file

Choose the answer file format in the wizard and paste or upload the file. Set users, passwords,
disks and the network in that file; Muxon's first-boot login settings cannot be combined with it.
Muxon encrypts the file, never shows it again and removes the disk that carries it afterwards.
The file must be at most 256 KB. Where the installer supports it, use password hashes.

### Proxmox VE (`answer.toml`)

Prepare the ISO once, on a Debian or Proxmox machine, before uploading it:

```bash
apt install proxmox-auto-install-assistant xorriso
proxmox-auto-install-assistant prepare-iso proxmox-ve.iso \
  --fetch-from partition --partition-label proxmox-ais
```

Upload the ISO the tool writes. See Proxmox's
[automated installation](https://pve.proxmox.com/wiki/Automated_Installation) guide for the file.
If the installed system does not run `qemu-guest-agent`, the status shows **UNCONFIRMED** even
when the install succeeded. Install it in the new system with `apt install qemu-guest-agent`.
To run VMs inside the new Proxmox, also turn on **nested virtualization** in the wizard.

### Fedora, RHEL and Rocky (`ks.cfg`)

No ISO preparation is needed. Include `qemu-guest-agent` in the `%packages` section so Muxon can
tell that the install finished.

The installer keeps a copy of `ks.cfg` in the new system at `/root/original-ks.cfg`. Use password
hashes only, and delete that copy if the file holds anything else secret. A network installer ISO
also needs internet access or a local package mirror.

### Install status

The VM shows **COMPLETE** once the guest agent of the installed system answers. After 60 minutes
without an answer it shows **UNCONFIRMED**. The VM keeps running; check its console.

### Using the API

Send `install_iso_content_item_id`, and optionally
`answer_file: {"format": "proxmox" | "kickstart", "content": "..."}`, in the VM create request.
To eject the ISO, call `detach-iso` with `{"device_name": "install"}`.
