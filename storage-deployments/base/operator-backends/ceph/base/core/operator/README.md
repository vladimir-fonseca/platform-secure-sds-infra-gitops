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
# operator

The Rook-Ceph operator itself is installed from the reviewed upstream Helm chart in
`base/kustomization.yaml`.

This folder remains present by design because the module model requires a visible operator boundary
even when operator-scoped authored Kubernetes objects are minimal in the shared base. If the package
later needs operator-only RBAC extensions, ConfigMaps, or namespace-local policy objects, those
objects belong here rather than in `runtime/`.
