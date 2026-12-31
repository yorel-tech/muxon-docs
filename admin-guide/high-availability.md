---
title: Three servers
audience: admin
---

# Run Muxon Enterprise on three servers

On one server, Muxon is away while that server is down. Your virtual machines keep running, but nobody can sign
in, change anything or open a console. With three servers, Muxon goes on when any one of them is lost.

This is a feature of Muxon Enterprise.

## What you get

- One Muxon with one address, one database and one set of users. All three servers work at the same time, and
  requests are spread over them.
- Two copies of each Muxon service and of the sign-in service, always on different servers, and a gateway on each
  server.
- PostgreSQL on each server. One copy takes the changes, and a change is confirmed only once a second server has
  stored it.

| What happens | What people notice |
|---|---|
| A server is lost that does not run the main database | Requests fail for about 15 seconds at most |
| The server with the main database is lost | Sign-in, the API and the console work again within 2 minutes |
| You restart a server after `drain`, or upgrade Muxon | A request may wait for some seconds |
| Two servers are lost | Muxon refuses changes until a second server is back. Virtual machines keep running |

Work that a lost server was doing, such as creating a virtual machine, is taken over by another one within 5
minutes. A console that ran through the lost server closes and can be opened again.

## Plan

You need:

- **Three servers** with Linux on x86-64 and systemd, or three VMs of the
  [Enterprise appliance](proxmox-appliance-deploy.md#three-appliances). Each needs at least 4 CPUs, 8 GB of memory
  and 50 GB of free disk space below `/var/lib/rancher`. We recommend SSDs.
- **Three different physical machines.** Three VMs on one Proxmox node are all lost with that node. Turn off
  Proxmox HA for these VMs, or let it start them again on their own node only.
- **An NFS share** (version 4.1) for uploaded images, with the export option `no_root_squash`. If the share is
  away, people can still sign in and work with virtual machines, and only uploads and copies fail. The database is
  never on the share.
- **One unused IP address** in the network of the servers, which Muxon moves to a server that works. With a load
  balancer of your own you do not need it: send TCP 443 to all three servers and check
  `https://<server>/api/oidc-config`.
- **The same time** on all servers, from a time server.
- Optionally a certificate for the name that people will use. Without one, Muxon makes its own authority, and you
  add its certificate to your browsers.

Between the three servers, open TCP 2379, 2380, 6443 and 10250, and UDP 51820 (UDP 8472 with `--plain-traffic`).
People and API clients need only TCP 443. The traffic between the servers is encrypted with WireGuard.

A round trip between the servers should take less than 10 ms, so use one site, not two.

## Install

This section is for Linux servers. For appliances, see
[Three appliances](proxmox-appliance-deploy.md#three-appliances).

Unpack the kit on each server. `muxon-ha-<version>-images.tar.gz` also holds all container images, for servers
without a registry.

```bash
tar -xzf muxon-ha-<version>.tar.gz && cd muxon-ha-<version>
```

On the first server:

```bash
sudo ./muxon-ha.sh install \
  --address 192.0.2.10 \
  --host muxon.example.com \
  --nfs nas.example.com:/export/muxon \
  --admin admin@example.com \
  --cert muxon.crt --key muxon.key
```

The command first checks the server and lists everything that is wrong, without changing anything. At the end it
prints a join code. On the second server, and then on the third:

```bash
sudo ./muxon-ha.sh join MUXON1-...
```

Muxon starts when the second server has joined, and can lose a server once the third one has. The first join
prints the first password of the administrator.

- A join code ends after 24 hours. `sudo ./muxon-ha.sh status --join-code` prints a new one and ends the old one.
  Treat it like a password, because it leads to every secret of the setup.
- All servers need a kit of the same version.
- `--load-balancer` replaces `--address` if you have a load balancer.
- `--database-url` and `--keycloak-database-url` use a PostgreSQL of your own, which you then keep available and
  back up yourself.
- `./muxon-ha.sh --help` lists all options.

[Install the license](enterprise-license.md) afterwards. An expired license never stops a server, a failover or a
backup.

## See whether everything runs

```bash
sudo ./muxon-ha.sh status
```

It lists the servers, the copies of each service and the database, and says `All is well: Muxon can lose any one
server`, or what is missing. The exit code tells your monitoring the same.

The console shows it under **Platform > Servers**. If a copy or a copy of the database is missing for two minutes,
Muxon raises the critical alert *A server or copy is missing*. Set up [email or a webhook](monitoring-and-logging.md)
for alerts: with two servers left everything still works, so nobody notices otherwise.

## Restart or update a server

One server at a time:

```bash
sudo ./muxon-ha.sh drain muxon-2     # on any server: moves its work away
# update and restart muxon-2
sudo ./muxon-ha.sh resume muxon-2    # waits until every copy is back
```

Do not go on with the next server before `resume` has ended.

A server that lost its power needs nothing: it joins again when it starts.

## Replace a server

When a server is broken for good, run this on one of the other two:

```bash
sudo ./muxon-ha.sh replace-server muxon-3
```

It removes the server and prints a join code. Run `join` with it on the new server. Never start the old server again
as it was. To use it for something else, run `k3s-uninstall.sh` on it first.

## Back up and restore

Three servers protect you from a broken server, not from a mistake or a lost site. So also make backups, and keep
them somewhere else:

```bash
sudo ./muxon-ha.sh backup -o /mnt/backup/muxon/
sudo ./muxon-ha.sh restore /mnt/backup/muxon/<archive>.tar.gz
```

The archive holds the databases, secrets, settings and images, so only administrators should be able to read it.
`restore` saves the present contents first and stops Muxon while it runs.

## Upgrade

Unpack the new kit on each server. On servers without a registry, load its images on each one first:

```bash
sudo ./muxon-ha.sh load-images
```

Then run this on one server:

```bash
sudo ./muxon-ha.sh upgrade
```

It needs all servers and copies, makes a backup, updates the database, and replaces one copy at a time while people
work. If a new copy does not start, the old version is put back. Upgrade one release at a time; the command names the
release in between if you skip one.

## When two servers are lost

Muxon refuses changes, because the server that is left cannot know whether the others still work. Virtual machines
keep running.

**One of the two can be started again:** start it. Muxon goes on by itself within some minutes. Then replace the
other one.

**Both are gone for good:** let the server that is left go on alone. Make sure that the other two are off and never
start again as they were, because the two of them together would go on as a second Muxon. Then run on the server that
is left:

```bash
sudo ./muxon-ha.sh recover
```

Muxon runs again after some minutes, on this server alone. Changes of the last moments before the loss can be missing
if only a lost server had them. The command prints a join code: add two new servers with it, one after the other,
soon. Until the first one has joined, the database confirms changes without a second copy, and `status` says so.

**No server is left, or `recover` fails:** install Muxon again and [restore a backup](#back-up-and-restore).

## Move from one server

1. On the old server, make a backup with [`./muxon.sh backup --stop`](backup-and-dr.md), and note its version.
2. Install three servers with the kit of the **same version**. The address and name may be different.
3. Copy the archive to one of them and run `sudo ./muxon-ha.sh restore <archive>`.
4. Sign in with your usual password, and check the providers and a console.
5. Turn the old server off. Two Muxons must not manage the same virtual machines.

A Core install becomes Enterprise with this step. If the name for browsers changes, tell your users, and change the
redirect addresses if you use an identity provider of your own.
