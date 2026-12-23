---
title: Providers
audience: admin
---

# Providers

Add and manage infrastructure providers.

## Cover
- Adding providers (libvirt, Proxmox, Kubernetes-like)
- Credential management and rotation
- Health/status checks
- Capability detection per provider type

## Trusting a Proxmox certificate

Muxon checks the certificate of every Proxmox server before it sends a password. A new Proxmox server uses a certificate signed by its own private authority, so Muxon refuses it until you say that you trust it. The endpoint must start with `https://`.

### Trust the server from the console

1. Go to **Providers** and add the provider, or select **Test connection** on an existing one.
2. Muxon shows the SHA-256 fingerprint of the certificate it received.
3. In Proxmox, open the node, then **System > Certificates**, and compare the fingerprint.
4. If they are the same, select **It matches, trust it**. If they are different, do not continue, because someone may be intercepting the connection.

Muxon then accepts only that certificate for the provider. When the certificate is renewed or replaced, the connection is refused and you have to compare and trust the new one.

### Other ways to trust a server

These settings go in the provider's `credentials` in the API:

| Key | Effect |
|-----|--------|
| `tlsFingerprint` | Accept only the certificate with this SHA-256 fingerprint. This is what the console saves. |
| `tlsCaCertificate` | Accept certificates signed by this authority (PEM). Use it for a cluster: on Proxmox, the file is `/etc/pve/pve-root-ca.pem`. The name in the endpoint must match the certificate. |
| `tlsVerify` | `"false"` turns the check off. Use it only in a lab, because anyone on the network can then read the password. |

Without any of these, the certificate must come from a public authority. `PATCH /api/v1/providers/{id}` changes only the keys you send, and an empty value removes one of these three keys.

### After an upgrade

Earlier versions did not check certificates. After the upgrade, existing Proxmox providers with a self-signed certificate stop connecting until you test the connection and trust the certificate. Muxon also encrypts the saved credentials again with a stronger method the first time it starts, and this needs no action. Back up the database first, because an earlier version cannot read the credentials after that.
