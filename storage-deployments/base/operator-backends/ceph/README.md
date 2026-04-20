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
# Rook-Ceph operator backend

This module defines the Ceph backend posture for `platform-secure-sds-infra-gitops`.

The reviewed ownership split is:

- `base/kustomization.yaml`
  - renders the upstream Rook-Ceph operator chart through Kustomize `helmCharts`
- `base/core/namespace/`
  - owns the dedicated namespace for the operator and runtime boundary
- `base/core/operator/`
  - keeps the operator boundary explicit even when the shared base does not yet need authored
    operator-only Kubernetes objects beyond the chart install itself
- `base/core/access/`
  - reserves the access boundary for backend-owned credential projection if a site later needs it
- `base/core/runtime/`
  - owns the Ceph custom resources that the Rook operator reconciles
- `base/core/services/`
  - owns backend-specific service exposure objects
- `base/core/policies/`
  - owns backend-specific guardrails such as disruption and runtime ingress posture

This module is intentionally written as architecture implementation rather than as a generated chart
dump. The operator boundary explains how Ceph is installed. The runtime boundary explains what the
operator is expected to reconcile.
