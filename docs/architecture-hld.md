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
# High-level design

## Purpose

This document defines the high-level design for `platform-secure-sds-infra-gitops`.

The package provides a GitOps-managed infrastructure foundation for secure SDS deployment across bare-metal, VM-based, and operator-driven execution models.

## Top-level layers

### 1. Bootstrap and app-of-apps layer

The bootstrap layer owns:

- package-scoped Argo CD project definition
- the bootstrap Application that hands off to the ApplicationSet layer

The bootstrap Application points to `appsets/`, which generates one site root Application per site overlay. Each generated site root then resolves to the explicit child `Application` set under `apps/base/core/`.

### 2. Platform layer

The platform layer owns the shared infrastructure foundation.

### 3. Networking layer

The networking layer owns the implementation components that realize the platform network model.

## BF-3 and DOCA-all scope

The BF-3/BF-4 package is implemented inside the networking layer through:

- `networking/base/dpf/`
- `networking/base/dpu-services/`
- `networking/base/hbn/`

## Hardware matrix and selective SR-IOV posture

The default site path does **not** enable SR-IOV broadly across every backend family. SR-IOV is intentionally selective and only remains active where the reviewed data-path model justifies VF-backed attachment in the default composition.

| Backend family | Default substrate / path | Default SR-IOV in site-default | Intent |
|---|---|---:|---|
| WEKA | RDMA-oriented storage data plane | Yes | Explicit per-PF VF-backed Net1 data path |
| Simplyblock | RDMA-oriented storage data plane | Yes | Explicit per-PF VF-backed Net1 data path aligned with WEKA-style isolation |
| Metal generic | Host-native / metal path | Yes | Selective VF-backed attachment remains enabled in the default site path |
| Ceph | Overlay / non-SR-IOV default path | No | Default composition does not place Ceph on the SR-IOV path |
| linux-vm-generic | KubeVirt VM backend | No | Kept off the default SR-IOV path unless a site explicitly qualifies it |
| ubuntu-vm | KubeVirt VM backend | No | Kept off the default SR-IOV path unless a site explicitly qualifies it |
| redhat-fedora-vm | KubeVirt VM backend | No | Kept off the default SR-IOV path unless a site explicitly qualifies it |
| vm-sds-generic | Generic VM SDS path | No | Kept off the default SR-IOV path unless a site explicitly qualifies it |
| netapp-dataontap | VM / appliance-oriented path | No | Kept off the default SR-IOV path in the current default composition |
