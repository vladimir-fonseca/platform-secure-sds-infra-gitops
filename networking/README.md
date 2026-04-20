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
# networking

This module groups the networking layers for `platform-secure-sds-infra-gitops`.

The parent `networking` module exists so site overlays can be expressed at the module boundary instead of being scattered across unrelated top-level paths.

## Ownership

- `base/` defines the neutral composition for the `networking` module.
- `overlays/site-default/` is the site-specific entrypoint for the current development site.
- child modules keep their own `base/` and `overlays/site-default/` structure so ownership stays explicit.

The parent module does not replace child ownership. It composes child layers so site activation remains reviewable in one place.


Additional BF-3/BF-4-specific child modules under `networking/base/` own the reviewed DPF control plane (`dpf`), reusable BF-3 DPU service catalog (`dpu-services`), and explicit HBN networking service layer (`hbn`) used by the full DOCA-all posture for this package.


## Storage-node hardware scope

The networking layer carries two reviewed storage-node hardware paths:

- **BlueField-3 / BlueField-4**
  - may use the DPF, DPU services, and HBN modules delivered through the Kubernetes operator path
- **ConnectX-7 / ConnectX-8 / ConnectX-9**
  - use the host SR-IOV and RDMA path directly and do not consume the BF-3/BF-4 DPU control-plane modules

The BF-3/BF-4 modules are therefore hardware-specific child modules under `networking/base/`, not a generic requirement for every storage node.
