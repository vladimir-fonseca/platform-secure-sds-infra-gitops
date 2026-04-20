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
# RUNBOOK

This runbook describes the operational bring-up sequence, validation points, and pre-deployment checks for the
`platform-secure-sds-infra-gitops` package.

## Activation model

The package uses a bootstrap → ApplicationSet handoff model.

1. `bootstrap/common/secure-sds-project.yaml` creates the Argo CD project boundary.
2. `bootstrap/site-default/root-application.yaml` points to `appsets/`.
3. `appsets/site-root-appset.yaml` generates one site root Application per discovered site.
4. Each generated site root Application points to `apps/overlays/<site>`.
5. The site root fans out to the explicit child Applications in `apps/base/core/`.

## Vault + External Secrets model

The package uses per-backend ClusterSecretStore isolation.

Current store set:
- `vault-weka`
- `vault-ceph`
- `vault-simplyblock`
- `vault-netapp`
- `platform-vault`

WEKA runtime and operator ExternalSecrets reference `vault-weka`.

## Vault/KMS bootstrap

The Vault/KMS layer includes the CA bootstrap path in the active reconciliation chain.

Relevant objects:
- `platform/base/vault-kms/core/tls/certificate-platform-ca.yaml`
- `platform/base/vault-kms/core/kustomization.yaml`

## SR-IOV posture

The default site path uses selective SR-IOV activation.

Active default SR-IOV backends:
- `weka`
- `simplyblock`
- `metal-sds-generic`

Generic VM-oriented backends and Ceph are not part of the active default SR-IOV path.

## Pre-deployment checklist

Review:
- `docs/pre-deployment-checklist.md`

## Suggested local validation

```bash
kustomize build appsets
kustomize build apps/overlays/site-default
kustomize build platform/overlays/site-default/shared-services
kustomize build platform/overlays/site-default/observability
kustomize build platform/overlays/site-default/kyverno
kustomize build networking/overlays/site-default/sriov
kustomize build networking/overlays/site-default/services
kustomize build storage-catalog/overlays/site-default
kustomize build storage-node-orchestration/overlays/site-default
kustomize build storage-deployments/overlays/site-default
```


## FIPS alignment

The package now carries active FIPS-oriented qualification in these paths:

- `platform/overlays/site-default/vault-kms/`
- `platform/overlays/site-default/kyverno/policies/`
- `storage-catalog/overlays/site-default/`
- `networking/overlays/site-default/dpf/`
