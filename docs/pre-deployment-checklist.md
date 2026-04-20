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
# Pre-deployment checklist

Use this checklist before activating any site from this package.

## Required substitutions

- Argo CD `repoURL` values if deploying from a fork, mirror, or alternate Git host
- Vault server URL, CA trust values, auth mount path, and backend roles
- image pins or digests for any backend you will activate
- SR-IOV PF names and VF budgets
- routed service addresses, VLANs, and site-specific network values
- inventory data, Metal3 endpoints, and backend node labels

## Backend activation review

### WEKA
- credentials supplied
- site values reviewed
- SR-IOV PF mapping validated

### Ceph
- device posture reviewed
- placement and storage-class expectations validated
- object/NVMe/TCP assumptions accepted

### Simplyblock
- placeholder/runtime completeness reviewed
- credentials and operator/runtime values supplied before activation

### Metal generic
- placeholder/runtime completeness reviewed before activation

## Security review

- backend-specific ClusterSecretStores exist and map to correct Vault paths
- CA bootstrap succeeds
- NetworkPolicies are accepted
- Kyverno posture is accepted

## Final checks

- `kustomize build` succeeds for all active site paths
- Argo CD repo is registered
- target namespaces and cluster access are in place
