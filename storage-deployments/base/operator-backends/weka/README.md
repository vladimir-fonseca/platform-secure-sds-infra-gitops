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
# WEKA operator backend

This module defines the WEKA backend posture for `platform-secure-sds-infra-gitops`.

The structure follows the reviewed operator ownership model:

- `base/kustomization.yaml`
  - renders the reviewed upstream WEKA operator chart through Kustomize `helmCharts`
- `base/core/namespace/`
  - owns backend namespaces that belong to this module
- `base/core/operator/`
  - owns operator-scoped authored objects that remain explicit in Git even though the chart renders
    from `base/kustomization.yaml`
- `base/core/access/`
  - owns backend-specific `ExternalSecret` objects for image-pull and runtime credentials
- `base/core/runtime/`
  - owns the WEKA custom resources that the operator reconciles
- `base/core/services/`
  - owns backend-owned service exposure objects
- `base/core/policies/`
  - owns backend-owned availability and maintenance guardrails

This module intentionally keeps Helm as the packaging source while preserving a GitOps-native
Kustomize base/overlay model. The result is readable as architecture implementation rather than as a
flat rendered bundle.
