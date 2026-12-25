---
title: Networking Operations
audience: user
---

# Networking Operations

Manage connectivity and security for workloads.

## Cover
- Assign IPs / network domains
- Security groups/firewall rules
- Load balancer usage (if available)
- Common network troubleshooting

## Connect a VPC to a remote site

A VPN tunnel connects the private network of a VPC to the network of an office or another datacenter over IPsec. Each VPC can have one tunnel. There is no page for it in the web console yet, so use the API.

You need:

- the permission `network:edit`
- a VPC with a subnet, and an unused floating IP in the same datacenter
- a remote gateway with a public IPv4 address that supports IKEv2 with a pre-shared key
- private networks that do not overlap the VPC

Create the tunnel:

```bash
curl -X POST "$MUXON/api/v1/tenants/$TENANT/vpcs/$VPC/vpn-tunnels" \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{
    "name": "office",
    "floatingIpId": "<floating IP>",
    "peerAddress": "198.51.100.2",
    "remoteCidrs": ["192.168.1.0/24"],
    "preSharedKey": "<at least 20 random characters>"
  }'
```

Then set up the remote gateway:

| Setting | Value |
|---|---|
| Peer address and peer ID | `localAddress` in the answer |
| Remote network | `localCidrs` in the answer, which is the CIDR of the VPC |
| Local network | the networks that you gave in `remoteCidrs` |
| Protocol | IKEv2, tunnel mode, pre-shared key |
| Algorithms | AES-256 with SHA-256 and group 14 or 19, or AES-256-GCM with group 20 |

If the gateway is behind NAT or sends a name as its ID, put that ID in `peerId`.

`status` says whether the edge node accepted the tunnel. `connectionState` says whether the remote gateway is connected, and is updated about every 30 seconds:

| `connectionState` | Check |
|---|---|
| `DOWN` | The pre-shared key, the peer ID and the networks must be the same on both sides. UDP ports 500 and 4500 and ESP must be open. |
| `UNKNOWN` | The edge node has not reported yet, or it cannot be reached. Ask your administrator. |

You do not need a route entry for the remote networks. The security groups of a VM still apply, so allow the remote network there.
