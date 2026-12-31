# Deploy the Muxon appliance on Proxmox (QCOW2 + Cloud-Init)

This guide shows how to deploy the **Muxon appliance QCOW2** on **Proxmox VE** and pass configuration via **Cloud-Init**.

The appliance holds everything it needs, including the container images, so it needs no internet access. It
installs nothing until it knows what it is for:

- **Alone:** one server runs all of Muxon.
- **First of three servers, or joining one:** see [Three appliances](#three-appliances) (Enterprise).

Sign in and run `sudo muxon-setup`, which asks, or let Cloud-Init set it as described below. On the first boot it
reads `/etc/muxon/appliance.env`, `/etc/muxon/helm-values.overrides.yaml` and the secrets in
`/etc/muxon/secrets/`, and generates the secrets that are missing.

---

## Prerequisites

- A Proxmox node (or cluster) with CLI access (`ssh root@<node>`)
- Storage available for VM disks:
  - Common choices: `local-lvm` (LVM-thin) or `local` (directory)
- The appliance QCOW2 file (for example `muxon-oss-<version>.qcow2`)

Optional but recommended:

- A Proxmox storage that supports **snippets** (often `local`) for custom Cloud-Init user-data

---

## 1) Upload the QCOW2 to the Proxmox node

From your workstation:

```bash
scp dist/muxon-oss-0.1.0.qcow2 root@<proxmox-node>:/root/
```

---

## 2) Create a VM shell (CPU, RAM, NIC)

Run on the Proxmox node:

```bash
VMID=120
STORAGE=local-lvm

qm create $VMID \
  --name muxon-appliance \
  --memory 8192 \
  --cores 4 \
  --net0 virtio,bridge=vmbr0

qm set $VMID --scsihw virtio-scsi-pci
```

Notes:

- Increase RAM/CPU if you enable bundled Keycloak/Postgres and run larger workloads.
- `virtio` networking is recommended for performance.

---

## 3) Import the QCOW2 as the VM’s disk

```bash
qm importdisk $VMID /root/muxon-oss-0.1.0.qcow2 $STORAGE
qm set $VMID --scsi0 $STORAGE:vm-$VMID-disk-0
qm set $VMID --boot order=scsi0
```

---

## 4) Add a Cloud-Init drive

```bash
qm set $VMID --ide2 $STORAGE:cloudinit
qm set $VMID --serial0 socket --vga serial0
```

---

## 5) Configure basic Cloud-Init (SSH + networking)

### SSH user and key

```bash
qm set $VMID --ciuser muxon
qm set $VMID --sshkeys /root/id_rsa.pub
```

### Networking

DHCP:

```bash
qm set $VMID --ipconfig0 ip=dhcp
```

Static IP (example):

```bash
qm set $VMID --ipconfig0 ip=192.168.1.50/24,gw=192.168.1.1
```

---

## 6) Pass Muxon config + secrets via Cloud-Init “snippets”

### 6.1 Create a Cloud-Init user-data snippet

On the Proxmox node, create:

`/var/lib/vz/snippets/muxon-user-data.yml`

```yaml
#cloud-config
write_files:
  # --- Secrets (if you provide them, the appliance will use these instead of generating) ---
  - path: /etc/muxon/secrets/muxon-passphrase
    permissions: "0600"
    content: |
      REPLACE_ME_muxon_passphrase

  - path: /etc/muxon/secrets/muxon-oidc-secret
    permissions: "0600"
    content: |
      REPLACE_ME_muxon_oidc_secret

  - path: /etc/muxon/secrets/muxon-db-password
    permissions: "0600"
    content: |
      REPLACE_ME_muxon_db_password

  - path: /etc/muxon/secrets/keycloak-admin-password
    permissions: "0600"
    content: |
      REPLACE_ME_keycloak_admin_password

  # First password of the administrator. It must be changed at the first login.
  - path: /etc/muxon/secrets/muxon-admin-password
    permissions: "0600"
    content: |
      REPLACE_ME_muxon_admin_password

  # --- Address and administrator ---
  - path: /etc/muxon/appliance.env
    permissions: "0644"
    content: |
      # Without a role, the appliance installs nothing and waits for "sudo muxon-setup".
      MUXON_ROLE=alone
      # The name or IP address that browsers use. Without it: the IP address of the VM.
      MUXON_PUBLIC_HOST=muxon.example.com
  - path: /etc/muxon/helm-values.overrides.yaml
    permissions: "0644"
    content: |
      # In the Enterprise appliance, indent these lines below "muxon-core:".
      bootstrap:
        initialConfig:
          systemAdminUserName: admin@example.com
```

`muxon-oidc-secret` is the **OIDC client secret** for the Keycloak client `muxon-api` (not the Keycloak admin password).

[Install Muxon Core](install-core.md) lists the other settings of the Helm chart.

### 6.2 Attach the snippet to the VM

```bash
qm set $VMID --cicustom "user=local:snippets/muxon-user-data.yml"
qm cloudinit update $VMID
```

To inspect what Proxmox will feed the VM:

```bash
qm cloudinit dump $VMID user
```

---

## 7) Boot and verify

Start the VM:

```bash
qm start $VMID
```

Follow first boot via serial console (recommended):

```bash
qm terminal $VMID
```

After boot, SSH in:

```bash
ssh muxon@<vm-ip>
```

Useful checks:

```bash
sudo systemctl status muxon-firstboot.service --no-pager
sudo journalctl -u muxon-firstboot.service -b --no-pager

sudo ls -l /etc/muxon/
sudo ls -l /etc/muxon/secrets/

sudo k3s kubectl get nodes
sudo k3s kubectl -n muxon get pods
```

---

## Three appliances

Three VMs of the Enterprise appliance form one Muxon that goes on when one of them is lost. Read
[Run Muxon Enterprise on three servers](high-availability.md) first: it lists what you need, such as an NFS share
and an unused IP address.

1. Create three VMs as above, each with at least 4 CPUs, 8 GB of memory and a disk of 100 GB, **on three different
   Proxmox nodes** and on storage that is local to each node. With shared storage, losing the storage stops all
   three. Do not clone a VM that was already set up.
2. On the first VM, run `sudo muxon-setup`, choose *the first of three servers* and answer the questions. At the end
   it shows a join code.
3. On the other two, one after the other, run `sudo muxon-setup`, choose *joins a first server* and enter the code.
   Each VM needs a host name of its own.
4. Run `sudo muxon-ha status` on any of them.

With Cloud-Init, put this into `/etc/muxon/appliance.env` of the first VM:

```bash
MUXON_ROLE=first
MUXON_HOSTNAME=muxon-1
MUXON_SHARED_ADDRESS=192.0.2.10
MUXON_PUBLIC_HOST=muxon.example.com
MUXON_NFS=nas.example.com:/export/muxon
MUXON_ADMIN=admin@example.com
```

and this into the one of the others, with the code that `sudo muxon-ha status --join-code` prints on the first one:

```bash
MUXON_ROLE=join
MUXON_HOSTNAME=muxon-2
MUXON_JOIN_CODE=MUXON1-...
```

A code ends after 24 hours. All commands of [three servers](high-availability.md) are there as `sudo muxon-ha`, for
example `sudo muxon-ha drain muxon-2`. If a VM is lost, replace it with a new one from the same image version.

Leave the VMs out of Proxmox HA, so that they never end up on the same node.

---

## Troubleshooting

### Cloud-Init did not apply

Check:

```bash
sudo cloud-init status --long
sudo tail -n 200 /var/log/cloud-init-output.log
```

### Keycloak / realm mismatch

If you use the embedded Keycloak, ensure your `issuerUri` realm matches the realm imported by the chart (`muxon-dev`).

### Secrets recovery

If the appliance generated secrets automatically, they are stored under:

- `/etc/muxon/secrets/`

and also copied into Kubernetes as:

- Secret `muxon-secrets` in namespace `muxon`

---

## Related documentation

- [Install Muxon Core](install-core.md) (VM appliance section)
- [Guest Customization — Template Preparation Guide](guest-customization-templates.md)

