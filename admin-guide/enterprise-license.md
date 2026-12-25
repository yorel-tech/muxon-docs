# Enterprise license

Muxon Enterprise is licensed by the CPU sockets of the nodes it manages. You receive the license as a signed
file. Muxon checks it on your own system and needs no internet connection for it.

Muxon Core needs no license.

## Install or renew a license

1. Sign in to the system console as a system administrator.
2. Open **Platform > License** and choose **Install license**.
3. Choose the file, or paste its text, and choose **Install**.

The new license replaces the current one at once. If Muxon refuses the file, the current license stays in use.

You can also use the API. This needs the permission `license:manage`:

```bash
jq -n --rawfile license example.lic '{license: $license}' |
  curl -X PUT https://muxon.example.com/api/v1/enterprise/license \
    -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d @-
```

## How sockets are counted

Muxon adds up the physical CPU sockets of all nodes, as the hypervisor reports them. The **License** page lists
them for each node. A node that has not reported its sockets yet counts as one. The number of cores and VMs does
not matter.

## What happens when the license does not cover your system

| Situation | What happens |
|---|---|
| The license ends within 30 days | The system console shows a warning. |
| More sockets are in use than licensed | The system console shows a warning. Enterprise features keep working for 30 days, then become read-only. |
| The license has expired, or none is installed | Enterprise features are read-only. |

A license is valid through its last day, in UTC.

**Read-only** means that you can look at Enterprise features but not change them. Core features keep working in
full: users can create, start, stop and delete VMs, and running VMs are never touched. You can also still add and
remove role bindings, so that you can take access away at any time.

API requests that are refused because of the license get status 403 and the code `LICENSE_READ_ONLY`.
