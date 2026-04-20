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
# access

The shared base does not currently require authored `ExternalSecret` objects or pull-secret
projection for the Rook-Ceph operator path.

This folder remains present to preserve the reviewed module structure. If a site later decides that
the Rook-Ceph operator or Ceph runtime needs backend-owned credential projection, those objects
belong here rather than in `operator/` or `runtime/`.
