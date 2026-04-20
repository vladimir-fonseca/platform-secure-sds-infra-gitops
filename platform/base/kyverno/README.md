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
# kyverno

This platform layer installs Kyverno and the shared management-cluster policy baseline for the package.

The authored policy set lives under `base/core/policies/` and follows the same explicit pattern as the reference package: numbered policy files, a flat `core/kustomization.yaml`, and Helm-driven controller installation through `base/kustomization.yaml`.

This policy layer is intended to support a HITRUST- and SOC 2-aligned governance posture for the platform. Shared admission controls belong here. Workload-specific guardrails that are truly owned by another module should remain with that module only when they are not package-wide policy concerns.
