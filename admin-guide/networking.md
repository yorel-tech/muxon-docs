---
title: Networking
audience: admin
---

# Networking

Configure network domains and security constructs.

## Cover
- Network domains/segments
- IPAM integration (if available)
- Security groups/firewall policies
- Load balancer support (if available)

## Allow site-to-site VPN

A tenant can connect a VPC to a remote site with one IPsec tunnel. Before that, a system administrator does three things:

1. Install strongSwan on the edge node of the datacenter. The steps, the ports that must be open and the limits are in `dev-docs/providers/edge-agent.md` of `muxon-core`, under "VPN tunnels".
2. Set `vpnSupported` in the network capabilities of the datacenter: `PUT /api/v1/datacenters/{datacenterId}/network-capabilities`.
3. Set `vpnAllowed` in the network policy of the tenant: `PUT /api/v1/admin/tenants/{tenantId}/network-policy`.

Both requests change only the fields that you send.
