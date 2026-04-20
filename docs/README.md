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
# Documentation index

This directory holds the architecture and implementation documents for `platform-secure-sds-infra-gitops`.

The documentation set is organized so the repository can be read as an architecture proposal first and as a GitOps implementation package second. The documents below reflect the current parent-module pattern, the corrected bootstrap and app-of-apps chain, the BF-3/BF-4-specific DPU deployment posture inside `networking/`, and the HITRUST- and SOC 2-aligned Kyverno policy layer.

## Document set

- `architecture.md`
  - concise architecture overview and design principles
- `architecture-hld.md`
  - high-level design for the secure SDS infrastructure platform
- `architecture-lld.md`
  - low-level design for the GitOps implementation model and deployment flows
- `repository-structure.md`
  - repository ownership model and directory layout
- `metal3.md`
  - conceptual and operational guide to Metal³ as the bare-metal control plane
- `kubevirt.md`
  - conceptual and operational guide to KubeVirt as the virtual machine control plane
- `gitops-implementation-guidelines.md`
  - mandatory authoring and repository rules
- `../RUNBOOK.md`
  - operator-facing bring-up, validation, and troubleshooting guide for the package

## Reading order

Read the documents in this order when reviewing the package as an architecture proposal:

1. `architecture.md`
2. `architecture-hld.md`
3. `architecture-lld.md`
4. `repository-structure.md`
5. `metal3.md`
6. `kubevirt.md`
7. `gitops-implementation-guidelines.md`
8. `../RUNBOOK.md`

This order moves from architecture intent to implementation detail and finally to operator execution.

The documentation set should remain aligned with the sync-wave annotations in `apps/base/core/*.yaml`. When child Application order changes, update the LLD, repository-structure document, and runbook in the same change.


- The Ceph backend in this package is modelled through the Rook-Ceph operator path, with the
  operator chart rendered from `storage-deployments/base/operator-backends/ceph/base/kustomization.yaml`. The Ceph runtime is positioned primarily for S3 object storage and NVMe/TCP service delivery, with a secondary RBD StorageClass retained for in-cluster block consumption.

The governance and policy sections of this package are written to support both HITRUST and SOC 2 control intent. They should be read as platform guardrails and implementation scaffolding for audited environments.


## Storage-node hardware note

The repository supports both DPU-attached and NIC-attached storage nodes. The BF-3/BF-4 package inside `networking/` applies to the BlueField branch only. ConnectX-attached storage nodes consume the SR-IOV and RDMA path directly and do not require the DPF, DPU services, or HBN modules.


## Additional design references

- `fips-140-alignment.md` — active package-level FIPS qualification posture and enforcement points.
