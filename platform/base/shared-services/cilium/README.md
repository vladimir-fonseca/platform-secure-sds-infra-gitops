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
# cilium

This shared service installs the platform Cilium control plane. The service remains overlay-free because the service-plane implementation is shared. Backend-specific service exposure is expressed in `networking/base/services/` overlays instead.
