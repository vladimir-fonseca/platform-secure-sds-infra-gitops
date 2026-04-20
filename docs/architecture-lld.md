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
# Low-level design

## Purpose

This document defines the low-level design for the GitOps implementation of `platform-secure-sds-infra-gitops`.

The low-level design translates the architecture into repository rules, module layout, application wiring, and implementation boundaries.

## Bootstrap and app-of-apps chain

### Bootstrap structure

`bootstrap/` contains:

- `common/secure-sds-project.yaml`
- `site-default/root-application.yaml`
- `site-default/kustomization.yaml`

The bootstrap layer owns only the Argo CD project and the single root application.

### Apps structure

`apps/` contains:

- `base/core/*.yaml` child `Application` objects
- `base/kustomization.yaml`
- `overlays/site-default/kustomization.yaml`

The bootstrap root application points to `apps/overlays/site-default`.

That site overlay resolves to `apps/base`, which fans out the explicit child Applications under `apps/base/core/`.

### Child Application rule

Each child `Application` object must:

- use the package-specific Argo CD project
- point to the canonical repo URL
- target a real site entrypoint path
- carry explicit sync-wave comments and annotations
- explain the ownership of the child layer in comments

## Parent and child module rule

### Parent grouping modules

Parent grouping modules collect submodules and site entrypoints.

Examples:

- `platform/`
- `networking/`
- `storage-node-orchestration/`
- `storage-deployments/`

These parent modules keep:

- `base/<child-module>/...`
- `overlays/site-default/<child-module>/...`

They do not invent their own `base/core` and `base/values` layers.

### Real child modules

Real child modules keep the full module pattern:

- `base/core/`
- `base/values/`
- `base/kustomization.yaml`
- `overlays/site-default/`

If a child module has no values yet, its `values/` directory should be retained with a `README.md`, not with a fake `kustomization.yaml`.

## Child Application sync-wave ordering

The sync-wave table below reflects the current `apps/base/core/*.yaml` ordering and should remain consistent with those manifests.

| Sync-wave | Application | Source path |
|---|---|---|
| -30 | `shared-services-cert-manager` | `platform/base/shared-services/cert-manager/base` |
| -29 | `shared-services-cilium` | `platform/base/shared-services/cilium/base` |
| -28 | `shared-services-eso` | `platform/base/shared-services/eso/base` |
| -27 | `observability-otel` | `platform/base/observability/otel/base` |
| -26 | `observability-prometheus` | `platform/base/observability/prometheus/base` |
| -25 | `observability-grafana` | `platform/base/observability/grafana/base` |
| -20 | `metal3` | `platform/base/metal3/overlays/site-default` |
| -15 | `inventory` | `inventory/overlays/site-default` |
| -10 | `kyverno` | `platform/base/kyverno/overlays/site-default` |
| -9 | `storage-node-orchestration` | `storage-node-orchestration/overlays/site-default` |
| -8 | `kubevirt` | `platform/base/kubevirt/overlays/site-default` |
| -8 | `dpf` | `networking/overlays/site-default/dpf` |
| -7 | `dpu-services` | `networking/overlays/site-default/dpu-services` |
| -6 | `vault-kms` | `platform/base/vault-kms/overlays/site-default` |
| -6 | `hbn` | `networking/overlays/site-default/hbn` |
| -5 | `kube-ovn` | `networking/overlays/site-default/kube-ovn` |
| -5 | `multus` | `networking/overlays/site-default/multus` |
| -5 | `whereabouts` | `networking/overlays/site-default/whereabouts` |
| -4 | `sriov` | `networking/overlays/site-default/sriov` |
| -4 | `ipvlan` | `networking/overlays/site-default/ipvlan` |
| -4 | `macvlan` | `networking/overlays/site-default/macvlan` |
| -3 | `services` | `networking/overlays/site-default/services` |
| -2 | `storage-catalog` | `storage-catalog/overlays/site-default` |
| 0 | `storage-deployments` | `storage-deployments/overlays/site-default` |

Shared services and observability reconcile directly from their `base/` paths because those child modules are intentionally overlay-free. Site-varying platform, networking, inventory, and storage layers reconcile through `overlays/site-default` entrypoints.

## Platform layer layout

`platform/base/` includes these submodules:

- `shared-services/`
- `observability/`
- `metal3/`
- `kubevirt/`
- `kyverno/`
- `vault-kms/`

`platform/overlays/site-default/` contains the site entrypoints for those same submodules.

### Shared services

Shared services include:

- cert-manager
- cilium
- eso

These are shared platform services and remain overlay-free at the service-module level.

### Observability

Observability includes:

- otel
- prometheus
- grafana

These are shared platform services and remain overlay-free at the service-module level.

### Kyverno policies

The Kyverno child module includes an explicit `policies/` section under `base/core/`. This section carries the numbered HITRUST- and SOC 2-aligned policy set, following the same authored pattern as the reference package.

## Networking layer layout

`networking/base/` includes these submodules:

- `kube-ovn/`
- `multus/`
- `sriov/`
- `whereabouts/`
- `ipvlan/`
- `macvlan/`
- `services/`
- `dpf/`
- `dpu-services/`
- `hbn/`

`networking/overlays/site-default/` contains the site entrypoints for those same submodules.

### BF-3 scope

The DPF, DPU services, and HBN area is scoped to BlueField-3 / BlueField-4 deployment through the Kubernetes operator path. This part of the package is not presented as a generic DPU abstraction.

### Interface composition rule

The repository is organized by implementation component. Architectural interfaces such as `Net1` and `Net2` are expressed through overlays and backend consumption rather than through top-level module names.

## Inventory and storage layers

### inventory/

The inventory layer contains platform inventory and host classification objects. It remains a standalone real child module and therefore keeps:

- `base/core/`
- `base/values/`
- `overlays/site-default/`

### storage-catalog/

The storage catalog contains:

- backend classes
- deployment profiles
- encryption policy references
- transport security profiles
- KMS profile references

It remains a standalone real child module.

### storage-node-orchestration/

The storage node orchestration layer uses the parent grouping pattern.

`storage-node-orchestration/base/` contains backend-oriented submodules:

- `default/`
- `metal-sds-generic/`
- `simplyblock/`
- `netapp-dataontap/`
- `weka/`

`storage-node-orchestration/overlays/site-default/` contains the site entrypoints for those same submodules.

### storage-deployments/

The storage deployment layer also uses the parent grouping pattern.

`storage-deployments/base/` is split by backend family:

- `operator-backends/`
- `vm-backends/`
- `metal-backends/`

Each family then contains real child backend modules.

`storage-deployments/overlays/site-default/` contains the site entrypoints for those backend family submodules.


For a conceptual and operational explanation of how Metal³ acts as the bare-metal control plane in this package, see `docs/metal3.md`.

For a conceptual and operational explanation of how KubeVirt acts as the virtual machine control plane in this package, see `docs/kubevirt.md`.


### Ceph backend posture

The Ceph backend uses the Rook-Ceph operator path. In this package the Ceph runtime is modelled primarily around a `CephObjectStore` for S3-compatible access and a `CephNVMeOFGateway` for NVMe/TCP access. A secondary RBD `StorageClass` remains in the repo for in-cluster block consumption, but it is not the primary Ceph service target.

The Kyverno module is structured so the shared policy set can be reviewed as a HITRUST- and SOC 2-aligned control layer. The implementation goal is consistent guardrail enforcement, not a claim that manifests alone satisfy audit evidence requirements.


## Storage-node hardware branches

The LLD keeps the storage-node hardware split explicit:

- **DPU-attached branch**
  - BlueField-3 / BlueField-4
  - inventory class example: `storage-node-dpu`
  - may consume the BF-3/BF-4 DPU modules under `networking/base/`
- **NIC-attached branch**
  - ConnectX-7 / ConnectX-8 / ConnectX-9
  - inventory class example: `storage-node-nic`
  - consumes the host SR-IOV and RDMA path directly

This keeps the BF-3/BF-4 package scoped to the hardware branch that actually uses it.
