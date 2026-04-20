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
# dpu-services

This networking child module owns the reusable DPF service templates,
configurations, and deployment compositions that make up the reviewed DOCA-all
service posture for BlueField-3 DPUs. The base remains backend-neutral. Site
and backend overlays are the place where concrete storage backends and service
bindings are qualified.
