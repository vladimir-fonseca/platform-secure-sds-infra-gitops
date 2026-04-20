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
# hbn

This networking child module owns the explicit Host-Based Networking service
layer for BlueField-3 DPUs. It is separated from generic DPU services so the
HBN service chain, OVN integration, and service-specific runtime settings stay
reviewable as their own architecture boundary.
