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
# cert-manager

This shared service installs the cluster-wide certificate automation layer. The module stays overlay-free because certificate issuance is a shared platform service, not a backend-specific runtime posture.
