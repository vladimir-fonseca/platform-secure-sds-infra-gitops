<!--
-----------------------------------------------------------------------------
Copyright (c) 2026 Vladimir Fonseca

This file is part of the platform-secure-sds-infra-gitops project.

Defines platform architecture, integration patterns, and deployment models.

Third-party components referenced here remain the property of their
respective owners.

Licensed under the Apache License, Version 2.0.
-----------------------------------------------------------------------------

-->
# inventory

This layer owns shared classification APIs and inventory objects used by the rest of the package.

## Storage hardware matrix

Storage nodes in this package are not limited to one hardware posture. The inventory model must support two reviewed classes:

- **DPU-attached storage nodes**
  - BlueField-3
  - BlueField-4
- **NIC-attached storage nodes**
  - ConnectX-7
  - ConnectX-8
  - ConnectX-9

The inventory layer therefore keeps the hardware branch explicit rather than implying that every storage node is a DPU node.

## Inventory intent

The inventory layer owns:
- shared CRDs such as `PlatformNodeClass`
- example node-class declarations
- shared platform profile declarations
- namespace ownership for inventory-scoped resources

The inventory layer does not decide backend assignment. Backend binding remains in `storage-node-orchestration/`.

## PlatformNodeClass examples

The base inventory content now includes two storage-node class examples:

- `storage-node-dpu`
  - reviewed for BlueField-3 / BlueField-4 attachment
  - `dpuRequired: true`
- `storage-node-nic`
  - reviewed for ConnectX-7 / ConnectX-8 / ConnectX-9 attachment
  - `dpuRequired: false`

This keeps the hardware split explicit in Git and avoids implying that the BF-3 package applies to every storage node in the platform.
