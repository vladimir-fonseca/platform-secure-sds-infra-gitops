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
# external-secrets-operator

This shared service installs the External Secrets Operator and the shared Vault-backed secret store definitions. It stays overlay-free because secret synchronization is a shared platform service.
