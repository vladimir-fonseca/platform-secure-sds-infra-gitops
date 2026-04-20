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
# GitOps implementation guidelines

These guidelines are mandatory for this repository.

## Core rules

- Every module follows the `base/core` and `base/values` pattern.
- `base/core` owns authored Kubernetes objects.
- `base/values` owns Git-tracked Helm values and shared defaults.
- `base/kustomization.yaml` composes authored resources and Helm chart rendering.
- Overlays own deployment-specific runtime decisions.
- Shared platform services do not use overlays.
- Comments explain ownership, intent, and operational boundary. Comments do not narrate history.

## Comment style

Comments should answer one of these questions:

- What responsibility does this layer own?
- Why is this object here?
- Why is this value shared in base rather than qualified in an overlay?
- What operational boundary does this enforce?
- What must be replaced before deployment?
