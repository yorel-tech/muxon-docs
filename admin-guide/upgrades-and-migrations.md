---
title: Upgrades and Migrations
audience: admin
---

# Upgrades and Migrations

## Docker Compose

Unpack the new install kit next to the old one, then:

```bash
cd new-kit
./muxon.sh upgrade --from ../old-kit
```

The command carries your secrets and settings over, fetches the new images, takes a backup and starts the new
version. Database migrations run at start.

- An upgrade has downtime. Jobs that are running are interrupted, so upgrade when none are.
- Running virtual machines are not affected.
- If an image cannot be fetched, nothing is upgraded.
- If the new version does not become healthy, the command prints the `restore` command that goes back.
- Downgrades between release numbers are refused, because database changes cannot be undone.

Enterprise installs need the two Enterprise images of the new version before the upgrade. See
`compose/README.md` in `muxon-enterprise`.

## Plugins

An upgrade includes the [plugins](plugins.md) that are on. Add `--accept-plugins` to allow what their new versions may
do in addition. Without it, the upgrade stops before it changes anything when there is something new.

## Check after an upgrade

Sign in, open a virtual machine's console, and start a small job such as testing a provider connection.

## Three servers

[Three servers](high-availability.md#upgrade) are upgraded while people work.

## Helm and appliance

`muxon.sh` does not cover these. See [Install Core](install-core.md).
