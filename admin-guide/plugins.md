---
title: Plugins
audience: admin
---

# Plugins

A plugin adds a feature to Muxon, with its own pages, permissions and API. It runs as a program of its own, next to
Muxon, with its own database. Muxon and your virtual machines do not depend on it.

Plugins that come with Muxon are in the install kit, and all are off at first. You can also register plugins of
others. Switch on only plugins from people you trust: their pages run in the browsers of your users, with the rights
of the user who opens them.

## Switch a plugin on

On one server with Docker Compose:

```bash
./muxon.sh plugin list
./muxon.sh plugin enable <name>
```

On three servers, run the same commands with `muxon-ha.sh` instead. The plugin then runs in two copies on different
servers.

The command shows what the plugin may do and asks you to confirm. Then it creates the database and the certificate of
the plugin, starts it and activates it. If the plugin does not work, it is off again, and Muxon runs on.

Some plugins can do more when you allow it. The command lists that as optional. Add it with
`--with <capability>`, or later under **Platform > Plugins** in the console.

| Capability | What the plugin may do |
|---|---|
| `api`, `ui-extension` | Answer requests of users, and show pages in the console |
| `directory-reader` | Read the names of tenants, datacenters, sizes, storage classes and devices |
| `email-sender` | Send emails to users who hold its permissions. It does not see their addresses |
| `usage-reader` | Read [usage records](billing.md), and what each tenant has (Enterprise) |
| `request-check` | [Refuse requests of users, or ask for approval](billing.md#plugins-that-check-requests) (Enterprise) |
| `resource-provider`, `service`, `runtime` | Add new kinds of resources and catalog items |

With an external database, the command prints the SQL that creates the database of the plugin. Run it there, then
repeat the command with `--database-ready`.

## Who can use it

A plugin brings its own permissions. Administrators have all of them while the plugin is on. Some are also part of
the built-in tenant roles, as the plugin defines. Add the others to custom roles as usual, see
[Identity and Access](identity-and-access.md).

Changes that users make through a plugin are in the audit log.

## When a plugin is down

**Platform > Plugins** shows the state of each plugin and its last error. Muxon checks each one every 30 seconds.

- Its pages show an error, and everything else works as before.
- Muxon raises the alert *Plugin is not answering*. It closes when the plugin works again. You do not need to do
  anything in Muxon.
- If the plugin checks requests, a setting of the plugin decides: requests go through without the check, which is the
  default, or they are refused until the plugin is back.

## Back up, restore and upgrade

Backups include the databases and secrets of plugins, and a restore brings back the plugins that were on. See
[Backup and DR](backup-and-dr.md).

An upgrade includes the plugins that are on. If a new version wants to do more than you allowed, the upgrade stops
before it changes anything and shows what is new. Run it again with `--accept-plugins` to allow it.

## Switch a plugin off

```bash
./muxon.sh plugin disable <name>
```

Its pages, its API and its permissions end at once. Its database stays, so you can switch it on again later. To
remove the data on one server, drop the database `muxon_plugin_<name>` and delete the folder
`secrets/plugins/<name>` of the kit.

## Plugins that are not in the kit

1. Under **Platform > Plugins**, choose **Register plugin** and paste the manifest that came with it.
2. Save the three certificate files. Muxon shows the key only once.
3. Start the plugin with these files. It must reach port 9095 of Muxon's `core-services`, and Muxon must reach the
   address in the manifest. The kits do not open port 9095 to other machines.
4. Switch the plugin on in the console and choose what it may do.

If a key gets into wrong hands, choose **New certificate** in the menu of the plugin. All earlier certificates stop
working at once.
