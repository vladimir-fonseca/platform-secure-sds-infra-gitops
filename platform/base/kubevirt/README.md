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
# kubevirt

This platform layer installs the KubeVirt control plane used by VM-oriented SDS backends and generic VM patterns. The base owns the shared virtualization substrate. VM flavor and backend-specific use remain overlay-owned.
