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
# vault-kms

This platform layer installs the shared Vault service used for KMS and KMIP integration. Overlay variance is intentionally avoided here because key-management authority is shared platform infrastructure.
