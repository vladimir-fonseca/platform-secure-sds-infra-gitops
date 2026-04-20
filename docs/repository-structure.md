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
# Repository structure

## Intent

This document explains the ownership model and directory layout for `platform-secure-sds-infra-gitops`.

The repository is structured so that parent grouping layers remain easy to read, while real child modules keep the full `base/core` and `base/values` pattern.

## Top-level layout

The major sections are:

- `bootstrap/`
- `apps/`
- `platform/`
- `networking/`
- `inventory/`
- `storage-catalog/`
- `storage-node-orchestration/`
- `storage-deployments/`
- `docs/`
- `RUNBOOK.md`

## Bootstrap and apps

### bootstrap/

The bootstrap layer owns only:

- the package-scoped Argo CD `AppProject`
- the single root `Application`

`bootstrap/site-default/root-application.yaml` points to `apps/overlays/site-default`.

### apps/

The apps layer is the app-of-apps fan-out layer.

It is intentionally flat and explicit:

- `apps/base/core/*.yaml` holds child `Application` manifests
- `apps/base/kustomization.yaml` composes the child Applications
- `apps/overlays/site-default/kustomization.yaml` provides the site entrypoint

### Child Application ordering

The `apps/base/core/*.yaml` files are the source of truth for child `Application` ordering. The current wave model is:

- `-30` cert-manager
- `-29` cilium
- `-28` eso
- `-27` otel
- `-26` prometheus
- `-25` grafana
- `-22` kyverno
- `-21` inventory
- `-22` kyverno
- `-21` inventory
- `-20` metal3
- `-9` storage-node-orchestration
- `-8` kubevirt and dpf
- `-7` dpu-services
- `-6` vault-kms and hbn
- `-5` kube-ovn, multus, and whereabouts
- `-4` sriov, ipvlan, and macvlan
- `-3` services
- `-2` storage-catalog
- `0` storage-deployments

Keep this list aligned with the actual annotations in `apps/base/core/*.yaml`.

## platform/

`platform/` is a parent grouping module.

### platform/base/

Contains these child modules:

- `shared-services/`
- `observability/`
- `metal3/`
- `kubevirt/`
- `kyverno/`
- `vault-kms/`

### platform/overlays/site-default/

Contains the site entrypoints for those same child modules.

## networking/

`networking/` is a parent grouping module.

### networking/base/

Contains these child modules:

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

### networking/overlays/site-default/

Contains the site entrypoints for those same child modules.

### BF-3/BF-4 package

The BF-3/BF-4 package is implemented inside the networking layer through:

- `networking/base/dpf/`
- `networking/base/dpu-services/`
- `networking/base/hbn/`

This is the BlueField-3 / BlueField-4 Kubernetes-operator and DOCA-all service posture for the package.

## inventory/

The inventory layer is a standalone real child module. It keeps:

- `base/core/`
- `base/values/`
- `overlays/site-default/`

## storage-catalog/

The storage catalog is a standalone real child module. It keeps:

- `base/core/`
- `base/values/`
- `overlays/site-default/`

## storage-node-orchestration/

`storage-node-orchestration/` is a parent grouping module.

### storage-node-orchestration/base/

Contains these child modules:

- `default/`
- `metal-sds-generic/`
- `simplyblock/`
- `netapp-dataontap/`
- `weka/`

### storage-node-orchestration/overlays/site-default/

Contains the site entrypoints for those same child modules.

## storage-deployments/

`storage-deployments/` is a parent grouping module.

### storage-deployments/base/

Contains backend family groupings:

- `operator-backends/`
- `vm-backends/`
- `metal-backends/`

Those groupings then contain the real backend child modules.

### storage-deployments/overlays/site-default/

Contains the site entrypoints for those backend family groupings.

## Real child module rule

Every real child module should keep:

- `base/core/`
- `base/values/`
- `base/kustomization.yaml`
- `overlays/site-default/`

If `values/` is empty, retain the directory with a `README.md`. Do not create fake Kustomize files to simulate content.

## Parent grouping rule

Parent grouping layers do not create their own `base/core` and `base/values` directories.

Their purpose is to collect child modules in `base/` and site entrypoints in `overlays/site-default/`.


## Ceph backend posture

The Ceph operator backend is implemented through Rook-Ceph. The runtime layer carries a `CephObjectStore` and a `CephNVMeOFGateway` because the backend is used primarily for S3 and NVMe/TCP service delivery. The RBD `StorageClass` is retained as a secondary in-cluster consumption path.


## Storage-node hardware matrix

The inventory and networking layers together model two storage-node hardware paths:

- `storage-node-dpu`
  - BlueField-3 / BlueField-4
  - may consume the BF-3/BF-4 DPU modules under `networking/base/dpf`, `networking/base/dpu-services`, and `networking/base/hbn`
- `storage-node-nic`
  - ConnectX-7 / ConnectX-8 / ConnectX-9
  - uses the host SR-IOV and RDMA path directly

This keeps the parent-module structure honest about where the BF-3/BF-4 package applies and where it does not.
