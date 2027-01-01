---
title: Storage Operations
audience: user
---

# Storage Operations

Work with volumes and snapshots.

## Choose storage for production

Use a storage class on shared storage for every VM that matters. Its disks can be reached from all servers, so the VM can be moved without copying them, and started elsewhere when a server fails. A class on local disks suits tests and data that you can create again. If the names of the classes do not say which is which, ask your administrator.

## Cover
- Create/attach/detach volumes
- Expand volumes
- Snapshots and restores
- Performance considerations by storage class
