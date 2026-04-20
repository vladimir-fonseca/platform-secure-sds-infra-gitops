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
# FIPS-140 alignment

This package uses the following governance split:

- shared **base** content carries the package-wide **HITRUST-aligned** control baseline
- **site-default** overlay content carries the default **FedRAMP-aligned** qualification posture
- active **FIPS-oriented** qualification for regulated deployment is implemented through overlay-owned runtime selection, overlay-owned policy, and overlay-owned profile qualification

## Active enforcement points

### Vault / KMS
- `platform/overlays/site-default/vault-kms/`

### Storage catalog security profiles
- `storage-catalog/base/core/encryption-policies/`
- `storage-catalog/base/core/kms-profiles/`
- `storage-catalog/base/core/transport-security-profiles/`
- `storage-catalog/overlays/site-default/`

### Kyverno policy enforcement
- `platform/overlays/site-default/kyverno/policies/`

### DPU / BlueField path
- `networking/overlays/site-default/dpf/`
