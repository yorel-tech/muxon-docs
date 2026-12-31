# Install Muxon Core

This guide explains how to install **Muxon Core** using:

- **Docker Compose** (good for single-host and trials)
- **Kubernetes with Helm** (good for production clusters)
- **VM appliance** (OVA/QCOW2 with embedded k3s)

You can use **bundled** PostgreSQL and Keycloak, or **your own** database and identity provider.

---

## What you will provide

| Item | Purpose |
|------|---------|
| **`initial-config.yaml`** | Instance name, admin emails, IdP URLs, JDBC URL, tenant defaults. **Passwords for the database and OIDC client are not trusted from this file for runtime** — they come from secret files (Docker/Kubernetes) or generated files (appliance). |
| **`muxon-passphrase`** | Used with instance metadata to derive encryption keys for stored secrets. |
| **`muxon-oidc-secret`** | OIDC client secret (must match your IdP client configuration). |
| **`muxon-db-password`** | PostgreSQL password for the Muxon DB user (must match the database). |
| **`keycloak-admin-password`** | Only if you run **bundled Keycloak** — admin password for the Keycloak container (separate from the OIDC client secret). |
| **`muxon-admin-password`** | Only if you run **bundled Keycloak** — first password of the Muxon system administrator. Keycloak asks for a new one at the first login. |
| **`muxon-tenant-admin-password`** | Docker Compose with **bundled Keycloak** only — first password of the tenant administrator, used when it is a different user from the system administrator. |

On first start, the **bootstrap-initializer** runs before the backend services: it applies database migrations, writes encrypted settings, and records bootstrap state. It generates **per-service** config files under `/etc/muxon/` (for example `core-services-application.yaml`) and each service loads its own file via Spring Boot.

---

## Prerequisites

### All installation modes

- A computer or server with **64-bit x86** (typical PC or VM).
- **Network**: stable connectivity; for production, DNS and TLS certificates where users access the UI and APIs.
- **Firewall**: allow inbound **443** for Docker Compose, which serves everything on one HTTPS address. Kubernetes and the appliance do the same.

### Docker Compose

- **Docker Engine** 24+ and **Docker Compose** v2 (often `docker compose`).
- On Linux, your user should be in the `docker` group *or* you run commands with `sudo`.
- **OpenSSL** and **curl** — required by the Compose install script (`./install.sh`) to generate secrets and check health.

Check:

```bash
docker version
docker compose version
```

### Kubernetes and Helm

- A working **Kubernetes** cluster, 1.30 or later, with a default storage class and something that gives a service of the type `LoadBalancer` an address. k3s has both. Turn off its Traefik (`--disable traefik`), because Muxon needs port 443.
- About 6 GB of free memory for one copy of everything.
- **`kubectl`** configured to talk to your cluster (`kubectl get nodes`).
- **Helm** 3.14 or later (`helm version`).

You need permission to create namespaces, secrets, config maps, deployments, services, and (if using bundled Postgres) persistent volumes.

### VM appliance

- A **hypervisor** (Proxmox, VMware, KVM/QEMU, cloud VM, etc.).
- Ability to set **cloud-init user data** or to **SSH** into the VM after first boot.
- Enough RAM and disk for k3s and containers (e.g. **4 GB RAM**, **50 GB** disk minimum — match your appliance image requirements).

---

## Concepts

### `initial-config.yaml`

This YAML file describes:

- `muxon.instanceName` / `instanceId`
- System admin username (must match a user your IdP knows)
- IdP (`issuerUri`, `clientId`, and a placeholder for client secret — the real secret is in `muxon-oidc-secret`)
- Tenants
- JDBC URL and DB username (password comes from the secret file)

Templates:

- Docker: `compose/initial-config.yaml.template` inside the Compose install kit (or the `muxon-core` repository). The install script renders it to `initial-config.yaml`.
- Kubernetes: generated from Helm `values.yaml`, or overridden with `helm install ... --set-file bootstrap.initialConfigYaml=./initial-config.yaml`

### Secrets (files, not environment variables)

**Prefer files or Kubernetes Secret mounts** instead of putting passwords in compose `environment:` or plain `values.yaml`. This reduces accidental leaks via `docker inspect` or shell history.

---

## Option A — Docker Compose

Compose is the simplest way to run Muxon Core on one server. It starts the web console, the API, the worker that carries out VM jobs, the VM console proxy and an HTTPS gateway, plus PostgreSQL and Keycloak if you want the bundled ones.

Plan for about 6 GB of RAM with the bundled PostgreSQL and Keycloak.

The preferred trial path is the **versioned Compose install kit** attached to the OSS GitHub Release. The kit is self-contained: you do not need a git checkout. It includes `install.sh` (guided install) and `INSTALL.md` (the same steps, run by hand).

### Download the release kit

1. Open the [Muxon Core build releases](https://github.com/yorel-tech/muxon-core-build/releases).
2. On the release for your version (for example `v1.2.3`), download `muxon-compose-install-1.2.3.tar.gz` or `muxon-compose-install-1.2.3.zip`. The Helm chart `muxon-core-1.2.3.tgz` is attached to the same release. Weekly image builds do not publish this kit.
3. Unpack it and enter the directory:

```bash
tar -xzf muxon-compose-install-1.2.3.tar.gz
cd muxon-compose-install-1.2.3
```

The `VERSION` file in the kit is the image tag Compose uses unless you override it. That tag matches the images published for the release.

### Guided install

Install Docker Engine 24+ and Compose v2 first if you have not already:

- **Ubuntu**: follow [Docker’s official install guide](https://docs.docker.com/engine/install/ubuntu/).
- **Other OS**: see [Docker Engine overview](https://docs.docker.com/engine/install/).

```bash
sudo systemctl enable --now docker
docker run --rm hello-world
./install.sh
```

Non-interactive example (bundled Postgres and Keycloak):

```bash
./install.sh --non-interactive \
  --profile internal \
  --public-host muxon.example.com \
  --admin-user admin@example.com
```

`--public-host` is the name or IP address that browsers will use for this server. Choose it before you install, because sign-in is tied to it. The default, `localhost`, only works in a browser on the server itself. If port 443 is taken, add `--https-port 8443`.

`./install.sh --help` lists flags. The script checks Docker, Compose v2, OpenSSL, and curl, creates `secrets/`, renders `initial-config.yaml`, `compose/.env` and the Keycloak realm import, starts Compose, and waits until every service is healthy.

### Sign in

Open `https://<public host>` and choose **Login**, then **System Login**.

The certificate is self-signed, so the browser warns on the first visit. To use your own, run the installer with `--tls-cert fullchain.pem --tls-key privkey.pem`.

The bundled Keycloak manages users at `https://<public host>/admin`. Sign in as `admin` with the password in `secrets/keycloak-admin-password`, and switch to the `muxon-dev` realm. You do not need it for everyday accounts or for Active Directory or LDAP sign-in, which are managed in Muxon; see [Identity and Access](identity-and-access.md#local-accounts).

### Manual install

Follow **`INSTALL.md`** in the unpacked kit. It lists the same phases as the script: prerequisites, `./scripts/create-secrets.sh`, placeholder substitution, Compose up (internal or external), health check, and uninstall. Keep the shipped templates unchanged and write the runtime files the checklist names (`initial-config.yaml` at the kit root, and `compose/keycloak/realm-muxon-dev.runtime.json` for the bundled IdP).

### Developer path (git checkout)

From a `muxon-core` checkout, the same entrypoint and checklist live at the repository root (`./install.sh` and `INSTALL.md`). Compose paths are relative to `compose/`.

To build a kit the way the release workflow does:

```bash
cd muxon-core-build
VERSION=1.2.3 ./scripts/package-compose-install.sh
```

Equivalent manual commands from the `muxon-core` directory (or an unpacked kit):

```bash
./scripts/create-secrets.sh
./install.sh --render-only --non-interactive --public-host muxon.example.com --admin-user admin@example.com
docker compose -f compose/muxon.yml up -d
docker compose -f compose/muxon.yml ps
curl -sS http://127.0.0.1:8080/actuator/health
```

External database and IdP (no bundled Postgres or Keycloak):

```bash
./install.sh --non-interactive \
  --profile external \
  --public-host muxon.example.com \
  --admin-user admin@example.com \
  --issuer-uri https://idp.example.com/realms/muxon \
  --datasource-url jdbc:postgresql://db.example.com:5432/muxon
```

That leaves the bundled PostgreSQL and Keycloak out. In your identity provider, register a public client named `muxon-web` (or pass `--web-client-id`) with the redirect address `https://muxon.example.com/auth/callback` and the web origin `https://muxon.example.com`.

---

## Option B — Kubernetes (Helm)

### Step 1 — Install `kubectl` and `helm`

Follow the official documentation for your OS:

- [kubectl install](https://kubernetes.io/docs/tasks/tools/)
- [Helm install](https://helm.sh/docs/intro/install/)

Confirm:

```bash
kubectl config current-context
helm version
```

### Step 2 — Create a namespace

```bash
kubectl create namespace muxon
```

### Step 3 — Create the Kubernetes Secret

From the directory where your secret **files** are:

```bash
kubectl create secret generic muxon-secrets \
  --namespace muxon \
  --from-file=muxon-passphrase=./secrets/muxon-passphrase \
  --from-file=muxon-oidc-secret=./secrets/muxon-oidc-secret \
  --from-file=muxon-db-password=./secrets/muxon-db-password \
  --from-file=keycloak-admin-password=./secrets/keycloak-admin-password \
  --from-file=muxon-admin-password=./secrets/muxon-admin-password
```

The last two are only for the bundled Keycloak. Add `muxon-tenant-admin-password` if the tenant administrator is another user than the system administrator. Add `muxon-metrics-token` if a Prometheus server reads `/metrics`.

Keep a copy of these files. Without the passphrase, the passwords stored in Muxon cannot be read.

### Step 4 — Write the values file

`my-values.yaml` with the bundled PostgreSQL and Keycloak:

```yaml
# The name or IP address that browsers will use
publicHost: muxon.example.com
bootstrap:
  initialConfig:
    systemAdminUserName: admin@example.com
```

With your own database and identity provider, add:

```yaml
postgres:
  enabled: false
keycloak:
  enabled: false
database:
  url: jdbc:postgresql://db.example.com:5432/muxon
  username: muxon
bootstrap:
  initialConfig:
    issuerUri: https://idp.example.com/realms/myrealm
```

Other settings that you may need:

| Setting | Meaning |
|---|---|
| `gateway.tls.existingSecret` | A secret of the type `kubernetes.io/tls` with your certificate for `publicHost`. Without it, the chart creates its own certificate authority. |
| `image.prefix`, `image.tag` | The registry and version of the Muxon images. A chart from a release already has the right ones. |
| `storage.size`, `storage.storageClass` | The volume for uploaded images. |
| `coreServices.replicas`, `orchestrator.replicas`, `consoleProxy.replicas`, `web.replicas`, `gateway.replicas` | More copies of a service. On more than one server, `storage.accessMode` must be `ReadWriteMany`. |

The values file replaces `initial-config.yaml`. You can still pass a whole file with `--set-file bootstrap.initialConfigYaml=./initial-config.yaml`.

### Step 5 — Install the chart

```bash
helm upgrade --install muxon ./muxon-core-1.2.3.tgz \
  --namespace muxon -f my-values.yaml --wait --timeout 15m
```

### Step 6 — Verify and sign in

```bash
kubectl -n muxon get pods
kubectl -n muxon get service gateway
```

Every pod is ready, apart from `muxon-bootstrap-1`, which is completed. `EXTERNAL-IP` of the gateway is the address that `publicHost` must lead to.

Without your own certificate, trust the authority of the install in your browser or operating system:

```bash
kubectl -n muxon get secret muxon-ca -o jsonpath='{.data.tls\.crt}' | base64 -d > muxon-ca.crt
```

Open `https://<publicHost>` and sign in as the system administrator with the value of `muxon-admin-password`. Keycloak asks you to choose a new password.

If a pod does not start, look at the job that prepares the database, and at the container that waits for it:

```bash
kubectl -n muxon logs job/muxon-bootstrap-1
kubectl -n muxon logs deploy/core-services -c settings
```

---

## Option C — VM appliance (k3s)

The appliance image includes **k3s**, preloaded container images, and a packaged **Helm chart** (`.tgz` under `/opt/muxon/charts/`). On first boot, **`muxon-firstboot.service`** imports images, creates the `muxon` namespace, creates **`muxon-secrets`**, and runs **`helm install`**.

### Operator cloud-init (recommended for automation)

Cloud-init configuration is a **`#cloud-config` YAML** file. You usually inject **files** using `write_files`, not loose “key=value” pairs.

- **Proxmox**: VM → **Cloud-Init** tab → **User data** → paste the YAML.
- **VMware**: VM settings → **vApp Options** / **Advanced** → **Properties** → user data (often **base64**-encode the whole YAML).
- **KVM / QEMU**: build a NoCloud seed ISO (`cloud-localds`) with your `user-data` file.
- **Public clouds**: paste into the instance **User data** field at launch.

**Example file (edit before use):** in the **`muxon-build`** repository, path  
`packer/cloud-init/operator-user-data.example.yaml` (used when building the appliance; copy it into your hypervisor’s user-data field).

Encode a secret for `encoding: b64`:

```bash
echo -n 'your-secret-value' | base64 -w0   # GNU coreutils
# macOS: echo -n 'your-secret-value' | base64
```

If you **omit** secret files, the first-boot script **generates** random files under `/etc/muxon/secrets/`. Retrieve them with `sudo cat` after boot. The first login is `admin@muxon.dev` with the password in `/etc/muxon/secrets/muxon-admin-password`, which must be changed at that login.

### Interactive wizard (alternative)

On an appliance image that includes the script:

```bash
sudo muxon-setup-wizard.sh
```

Or copy `muxon-build/scripts/appliance-setup-wizard.sh` from the platform build repo onto the VM and run it with `sudo bash`.

Then reboot or start the installer:

```bash
sudo systemctl start muxon-firstboot.service
```

### Monitor first boot

```bash
sudo journalctl -u muxon-firstboot.service -f
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
sudo k3s kubectl -n muxon get pods
```

### Build metadata on the VM

```bash
cat /etc/muxon/build.env
```

---

## Upgrading

- **Docker**: in the new kit, run `./muxon.sh upgrade --from <old kit>`. It backs up first. See [Upgrades and Migrations](upgrades-and-migrations.md) and [Backup and DR](backup-and-dr.md).
- **Helm**: back up the database, then run `helm upgrade` with the same values file. One job migrates the database. The new pods wait for it, and the old ones run until the new ones are ready.
- **Appliance**: build a new image from `muxon-build` and follow your migration runbook (backup Postgres first).

---

## Uninstalling

- **Docker Compose**: `docker compose -f compose/muxon.yml down` (add `-v` to remove volumes — **destroys the database, uploaded images and certificates**).
- **Helm**: `helm uninstall muxon -n muxon`. It keeps the volume claims `muxon-postgres` and `muxon-data` and the secret `muxon-ca`. Delete them too to **destroy the database, the uploaded images and the certificate authority**.
- **Appliance**: remove the VM or reinstall the OS image.

---

## Troubleshooting

| Symptom | Things to check |
|--------|------------------|
| Bootstrap fails on DB connection | JDBC URL, network policy, secret `muxon-db-password` matches Postgres. |
| `OIDC` / login errors | `issuerUri` and `clientId` / `muxon-oidc-secret` match the IdP client. |
| Keycloak never ready | Memory/CPU; check `kubectl logs -n muxon deploy/keycloak`. |
| Docker Compose: bundled Postgres/Keycloak do not start | `COMPOSE_PROFILES` in `compose/.env` must be `internal`. |
| Docker Compose: browser cannot open the console | Open the exact `--public-host` address with `https://`. Other names for the same server are not served. |
| Docker Compose: a service is not healthy | `docker compose -f compose/muxon.yml ps -a`, then `logs` for that service. `bootstrap` should show `Exited (0)`. |
| Permission denied on secrets | Files under `secrets/` should be readable only by you (`chmod 600`). |

For developers, see also [initial-bootstrap.md](../../muxon-core/dev-docs/initial-bootstrap.md).
