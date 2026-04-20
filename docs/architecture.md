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
# Architecture overview

## Intent

This document provides the concise architecture overview for `platform-secure-sds-infra-gitops`.

The package defines a GitOps-managed secure SDS infrastructure foundation that supports multiple backend execution models while preserving explicit ownership boundaries, strong security controls, and a repository structure that remains readable as architecture implementation.

## Design summary

The platform is organized around these major layers:

- bootstrap and app-of-apps
- platform control-plane services
- networking implementation components
- inventory and storage catalog
- storage node orchestration
- backend deployment layers

The repository is intentionally organized by module ownership. Architectural planes such as management, storage data, and tenant service are described in the architecture documents, while implementation components are modeled as explicit GitOps modules.

## Bootstrap and activation model

The activation chain is:

1. `bootstrap/site-default/`
2. package-scoped Argo CD `AppProject`
3. root `Application`
4. `apps/overlays/site-default`
5. `apps/base`
6. explicit child `Application` manifests under `apps/base/core/`

This keeps the fan-out layer flat and reviewable while preserving a site entrypoint for the package.

## Platform layer

The platform layer lives under `platform/base/` and is exposed through `platform/overlays/site-default/`.

It includes:

- shared-services
- observability
- metal3
- kubevirt
- kyverno
- vault-kms

Shared services and observability are platform-scoped services. They remain overlay-free at the service-module level even though the parent `platform/` grouping layer exposes site entrypoints.

## Networking layer

The networking layer lives under `networking/base/` and is exposed through `networking/overlays/site-default/`.

It includes:

- kube-ovn
- multus
- sriov
- whereabouts
- ipvlan
- macvlan
- services
- dpf
- dpu-services
- hbn

The repository is organized by networking component, not by interface name. Interface composition belongs in overlays and consumer modules.

### BF-3/BF-4-specific DPU scope

The DPF, DPU services, and HBN area is explicitly scoped to BlueField-3 / BlueField-4 deployment through the Kubernetes operator path. This area carries the DOCA-all service posture required by the BF-3/BF-4 package and is not presented as a generic DPU abstraction.

## Execution models

The storage deployment layer is divided by execution model:

- operator backends
- VM backends
- metal backends

Within the operator-backend family, Rook-Ceph is positioned primarily as an S3 and NVMe/TCP backend rather than as a general-purpose in-cluster CSI-first storage path.

This keeps backend-specific runtime logic separate from shared platform and networking layers.

## Security posture

The platform is designed around a secure-infrastructure posture.

Key properties include:

- self-encrypting drives with centralized key governance through Vault Enterprise and KMIP
- encryption in transit through the supported DPU and service-path model where applicable
- HITRUST- and SOC 2-aligned governance guardrails through the Kyverno policy layer
- explicit separation between management, storage data, and tenant service traffic

## Three-plane model

The architecture uses three planes:

- `eth0` for out-of-band management
- `Net1` for the high-performance storage data path
- `Net2` for tenant and service access

`Net1` is the only plane that consumes SR-IOV. `Net2` uses the routable service-plane model, shared service templates, and optional secondary attachment patterns where required.


For a conceptual and operational explanation of how Metal³ acts as the bare-metal control plane in this package, see `docs/metal3.md`.

For a conceptual and operational explanation of how KubeVirt acts as the virtual machine control plane in this package, see `docs/kubevirt.md`.

The governance layer is written to support a HITRUST- and SOC 2-aligned control posture. That alignment is expressed through policy intent, ownership metadata, workload hardening, and network controls. Certification remains a site and audit outcome, not a property of manifests alone.


## Storage-node hardware matrix

The platform supports two reviewed hardware branches for storage nodes:

- **BlueField-3 / BlueField-4**
  - DPU-attached storage nodes
  - may consume the BF-3/BF-4 Kubernetes-operator path in `networking/base/dpf`, `networking/base/dpu-services`, and `networking/base/hbn`
- **ConnectX-7 / ConnectX-8 / ConnectX-9**
  - NIC-attached storage nodes
  - use the host SR-IOV and RDMA path directly

This distinction matters because the BF-3/BF-4 package is not a universal requirement for every storage node in the platform.
