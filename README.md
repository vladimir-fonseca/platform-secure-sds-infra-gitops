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
# platform-secure-sds-infra-gitops

This package defines a GitOps-managed secure storage platform for Kubernetes environments that need:

- multi-backend software-defined storage deployment
- strict separation between reusable platform structure and site-qualified realization
- explicit networking, DPU, SR-IOV, security, observability, and key-management layers
- repeatable child-cluster storage onboarding through catalog, orchestration, and deployment stages

The package is not just a collection of manifests. It is an architectural control model for how a management cluster prepares platform services, defines storage capability, allocates storage nodes, and attaches backend-specific runtime stacks in a controlled sync-wave order.

The design keeps platform concerns explicit:

- **platform** owns foundational services, policy, observability, Metal3, Vault KMS, and KubeVirt
- **networking** owns the reviewed network control planes, attachment boundaries, DPF/HBN layers, SR-IOV, and backend-facing service exposure
- **inventory** owns infrastructure classification and node inventory intent
- **storage-catalog** owns reusable backend classes, policy objects, and deployment profiles
- **storage-node-orchestration** owns node-pool and backend-binding intent
- **storage-deployments** owns the actual backend runtime and operator realization

That separation is intentional. It keeps infrastructure definition, policy, networking, orchestration, and backend runtime attachment from collapsing into one opaque layer.

## Governance split

This package uses an explicit governance split:

- the shared **base** is the package-wide **HITRUST-aligned** control baseline
- the **site-default** overlay is the default **FedRAMP-aligned** and **FIPS-oriented** site qualification layer

That means reusable controls and package-wide guardrails belong in base. Site-qualified tightening, runtime qualification, and default operational posture for regulated deployment belong in `overlays/site-default/`.

## What this package does

At runtime, this package is intended to work as a control loop chain:

1. the management cluster installs foundational shared services, observability, policy, Metal3, Vault KMS, KubeVirt, and networking layers in a defined sync-wave order
2. the inventory and storage-catalog layers define reusable infrastructure classes, backend classes, transport and encryption posture, and deployment profiles
3. storage-node-orchestration defines which storage nodes and backend bindings are eligible for a given backend family
4. networking overlays prepare backend-specific attachment boundaries, SR-IOV realization, service exposure, DPF configuration, and HBN posture
5. storage-deployments attaches the reviewed backend runtime for WEKA, Ceph, Simplyblock, VM-based backends, and metal-based backends

This means the package should be read as a platform architecture and implementation scaffold for secure SDS lifecycle management, not as a generic collection of independent YAML files.

## What is modeled here

The package is organized around six responsibilities:

**platform**  
Defines the foundational platform layer: shared services, observability, policy, Metal3, Vault KMS, and KubeVirt.

**networking**  
Defines the network control and attachment layers: Multus, SR-IOV, Kube-OVN, Whereabouts, IPvlan, Macvlan, service exposure, DPF, DPU services, and HBN.

**inventory**  
Defines reusable infrastructure inventory, node classification, and hardware-facing intent.

**storage-catalog**  
Defines reusable storage backend classes, policy objects, deployment profiles, transport posture, encryption posture, and KMS profile intent.

**storage-node-orchestration**  
Defines the orchestration boundary between storage nodes and backend families through node pools and backend bindings.

**storage-deployments**  
Defines the actual backend runtime realization, including operator-backed, VM-backed, and metal-backed storage implementations.

That separation is deliberate. It keeps structural platform intent, backend policy, node orchestration, and deployed runtime realization as distinct concerns.

## What this repo contains

This repository is split into logical layers:

1. **Bootstrap**
   - establishes the Argo CD project boundary and root application entrypoint into the ApplicationSet layer

2. **Appsets**
   - generates one site root Application per discovered site
   - keeps site-root fan-out dynamic instead of hand-maintained static root Applications

3. **Apps**
   - defines the app-of-apps chain and Argo CD child applications
   - expresses the operational sync-wave order for every major layer

4. **Platform**
   - installs shared services, observability, Kyverno, Metal3, Vault KMS, and KubeVirt

5. **Networking**
   - installs network control layers and backend-facing attachment/service layers
   - includes DPF, DPU services, HBN, SR-IOV, service exposure, and secondary network implementations

6. **Inventory**
   - defines the infrastructure-facing classification and reusable inventory model

7. **Storage catalog**
   - defines reusable backend classes, policy sets, deployment profiles, transport posture, encryption posture, and KMS posture

8. **Storage node orchestration**
   - defines node pools and backend bindings that connect infrastructure inventory to backend runtime realization

9. **Storage deployments**
   - installs or defines the backend runtime stacks for:
     - WEKA
     - Ceph
     - Simplyblock
     - VM-backed generic backends
     - metal-backed generic backends

## Repository layout

```text
platform-secure-sds-infra-gitops/
├── .gitignore
├── README.md
├── RUNBOOK.md
├── appsets/
├── docs/
│   ├── README.md
│   ├── architecture.md
│   ├── architecture-hld.md
│   ├── architecture-lld.md
│   ├── repository-structure.md
│   ├── overlay-ownership-rules.md
│   ├── networking-sriov-dpu-overlay-design.md
│   ├── fips-140-alignment.md
│   ├── gitops_sync_wave_orchestration.svg
│   ├── networking_planes_architecture.svg
│   ├── security_architecture.svg
│   └── storage_backend_families.svg
├── apps/
│   ├── base/
│   └── overlays/
├── bootstrap/
│   ├── common/
│   └── site-default/
├── inventory/
│   ├── base/
│   └── overlays/
├── networking/
│   ├── base/
│   └── overlays/
│       └── site-default/
├── platform/
│   ├── base/
│   └── overlays/
│       └── site-default/
├── storage-catalog/
│   ├── base/
│   └── overlays/
│       └── site-default/
├── storage-deployments/
│   ├── base/
│   └── overlays/
│       └── site-default/
└── storage-node-orchestration/
    ├── base/
    └── overlays/
        └── site-default/
```

## High-level flow

### 1. Management cluster bootstraps the GitOps control boundary
Argo CD reconciles:

- the project boundary
- the bootstrap Application
- the ApplicationSet layer
- the generated site root Application
- the site app-of-apps overlay

### 2. Platform services establish the management-cluster foundation
The platform layer rolls out:

- shared services
- observability
- policy
- Metal3
- Vault KMS
- KubeVirt

### 3. Networking establishes the storage-facing transport model
The networking layer rolls out:

- Multus
- Whereabouts
- Kube-OVN
- SR-IOV
- IPvlan / Macvlan
- backend-facing services
- DPF / DPU services
- HBN

### 4. Inventory and catalog define reusable infrastructure and storage intent
These layers define:

- node inventory and infrastructure classes
- backend classes
- deployment profiles
- transport posture
- encryption posture
- KMS posture

### 5. Storage node orchestration selects backend-eligible nodes
This layer declares:

- StorageNodePools
- backend bindings
- orchestration intent between infrastructure and runtime

### 6. Storage deployments instantiate backend runtime stacks
This layer attaches:

- operator-backed storage backends
- VM-backed storage backends
- metal-backed storage backends

## Deployment order

```text
Stage  Layer / concern                                 Path
-----  ----------------------------------------------  ---------------------------------------------------------
1      Bootstrap project boundary                      bootstrap/common/secure-sds-project.yaml
2      Bootstrap entrypoint to ApplicationSet layer    bootstrap/site-default/root-application.yaml
3      ApplicationSet site-root generation             appsets/site-root-appset.yaml
4      Site app-of-apps overlay                        apps/overlays/site-default
5      Shared services                                 platform/overlays/site-default/shared-services
6      Observability                                   platform/overlays/site-default/observability
7      Kyverno policy boundary                         platform/overlays/site-default/kyverno
8      Inventory                                       inventory/overlays/site-default
9      Metal3 infrastructure                           platform/overlays/site-default/metal3
10     Vault KMS                                       platform/overlays/site-default/vault-kms
11     KubeVirt                                        platform/overlays/site-default/kubevirt
12     Storage-node orchestration                      storage-node-orchestration/overlays/site-default
13     DPF                                             networking/overlays/site-default/dpf
14     DPU services                                    networking/overlays/site-default/dpu-services
15     HBN                                             networking/overlays/site-default/hbn
16     Multus / Whereabouts / Kube-OVN                 networking/overlays/site-default/{multus,whereabouts,kube-ovn}
17     SR-IOV / IPvlan / Macvlan                       networking/overlays/site-default/{sriov,ipvlan,macvlan}
18     Backend-facing services                         networking/overlays/site-default/services
19     Storage catalog                                 storage-catalog/overlays/site-default
20     Storage deployments                             storage-deployments/overlays/site-default
```

This is the operational dependency chain. The app-of-apps definitions and sync-wave annotations are the source of truth for actual Argo CD ordering.

## Child Application ordering

> Note: `shared-services` and `observability` are rendered through grouped site-default entrypoints. Platform child applications now render through the rule-compliant `platform/overlays/site-default/<child-module>` paths so site-qualified posture stays inside the site-owned overlay boundary.

```text
Wave  Application                     Path                                           Target namespace
----  ------------------------------  ---------------------------------------------  --------------------
-30   shared-services-cert-manager    platform/overlays/site-default/shared-services cert-manager
-29   shared-services-cilium          platform/overlays/site-default/shared-services kube-system
-28   shared-services-eso             platform/overlays/site-default/shared-services external-secrets
-27   observability-otel              platform/overlays/site-default/observability   observability
-26   observability-prometheus        platform/overlays/site-default/observability   observability
-25   observability-grafana           platform/overlays/site-default/observability   observability
-22   kyverno                         platform/overlays/site-default/kyverno         kyverno
-21   inventory                       inventory/overlays/site-default                fleet
-20   metal3                          platform/overlays/site-default/metal3          metal3-system
-11   vault-kms                       platform/overlays/site-default/vault-kms       vault
-9    storage-node-orchestration      storage-node-orchestration/overlays/site-default fleet
-8    kubevirt                        platform/overlays/site-default/kubevirt        kubevirt
-8    dpf                             networking/overlays/site-default/dpf           dpf-operator-system
-7    dpu-services                    networking/overlays/site-default/dpu-services  dpf-operator-system
-6    hbn                             networking/overlays/site-default/hbn           dpf-operator-system
-5    kube-ovn                        networking/overlays/site-default/kube-ovn      kube-system
-5    multus                          networking/overlays/site-default/multus        multus-system
-5    whereabouts                     networking/overlays/site-default/whereabouts   whereabouts-system
-4    ipvlan                          networking/overlays/site-default/ipvlan        networking-system
-4    macvlan                         networking/overlays/site-default/macvlan       networking-system
-4    sriov                           networking/overlays/site-default/sriov         sriov-system
-3    services                        networking/overlays/site-default/services      fleet
-2    storage-catalog                 storage-catalog/overlays/site-default          fleet
 0    storage-deployments             storage-deployments/overlays/site-default      fleet
```

## Important repository rules

### Overlay structure rule

Every overlay tree follows:

- `overlays/<site>/<child-module>`

Child modules do not own top-level overlay trees under `overlays/`. The site owns the overlay boundary.

### Overlay-owned qualification rule

The overlay ownership rule also applies to qualification posture:

- overlays own operator and runtime image pins
- the shared base must not carry environment-specific image qualification
- the base defines structure, common defaults, and shared intent
- the overlay defines the pinned image version actually qualified for that environment

Practical interpretation:

- operator image tags or digests belong in site or environment overlays
- backend runtime image tags or digests belong in site or environment overlays
- the base should only hold image values when they are truly universal and intentionally global
- if there is any doubt, prefer overlay ownership

Where no overlay-specific qualification exists yet, the base may temporarily retain a safe default so the package does not fall back to an implicit floating reference.

### Base structure rule

Normalized child modules follow this pattern:

- `core/`
- `values/`
- `kustomization.yaml`

Nested child `base/` and `overlays/` trees are not part of the accepted model.

## Important package elements

These elements are intentionally explicit and should not be stripped out when simplifying documentation:

- Argo CD sync-wave ordering
- actual repository layout
- overlay ownership rules
- image qualification ownership rules
- SR-IOV / DPU design boundaries
- environment-specific placeholders that must be replaced
- distinction between structural base content and site-qualified overlay realization
- common validation commands and failure modes
- package-specific intent, not only generic platform language

## Networking and DPU posture

This package keeps the networking model explicit rather than hiding it behind one opaque backend layer.

Important current design points include:

- WEKA uses a 4-port per-PF SR-IOV Net1 design
- Simplyblock follows the same per-port SR-IOV pattern as WEKA
- the default SR-IOV path is intentionally selective and limited to:
  - `weka`
  - `simplyblock`
  - `metal-sds-generic`
- VM-oriented backends are not on the default SR-IOV path
- Metal remains TCP-oriented and does not set `isRdma: true`
- DPU flavor configuration is explicit and modeled as a provisioning object
- site overlays carry the backend-facing SR-IOV and service activation chain

See:

- `docs/networking-sriov-dpu-overlay-design.md`
- `docs/networking_planes_architecture.svg`

## Storage backend families

The package currently models:

- operator-backed backends
  - WEKA
  - Ceph
  - Simplyblock
- VM-backed backends
  - linux-vm-generic
  - ubuntu-vm
  - redhat-fedora-vm
  - netapp-dataontap
  - vm-sds-generic
- metal-backed backends
  - metal-sds-generic

See:

- `docs/storage_backend_families.svg`

## Placeholder substitutions before deployment

The package intentionally contains modeled examples and placeholder values. Before using it in a real environment, replace at least:

- backend endpoints and VIPs
- secret references and secret payload sourcing
- image repositories or digests where your environment requires different registries
- exact network addresses, VLANs, and routed-service exposure values
- site-specific storage node labels or inventory values
- any example KMS, PKI, or certificate data

Treat placeholders as review markers, not safe production defaults.

## Bootstrap

```bash
kubectl apply -f bootstrap/common/secure-sds-project.yaml
kubectl apply -f bootstrap/site-default/root-application.yaml -n argocd
```

## Local render checks

```bash
kustomize build appsets
kustomize build apps/overlays/site-default
kustomize build inventory/overlays/site-default
kustomize build platform/overlays/site-default/kyverno
kustomize build platform/overlays/site-default/shared-services
kustomize build platform/overlays/site-default/observability
kustomize build platform/overlays/site-default/metal3
kustomize build platform/overlays/site-default/vault-kms
kustomize build platform/overlays/site-default/kubevirt
kustomize build networking/overlays/site-default/sriov
kustomize build networking/overlays/site-default/services
kustomize build storage-catalog/overlays/site-default
kustomize build storage-node-orchestration/overlays/site-default
kustomize build storage-deployments/overlays/site-default
```

## High-level validation

```bash
kubectl get applications -n argocd
kubectl get appprojects -n argocd
kubectl get clusterpolicies.kyverno.io
kubectl get storagenodepools.storage.platform.secure-sds.io -A
kubectl get storagebackendbindings.storage.platform.secure-sds.io -A
kubectl get externalsecrets.external-secrets.io -A
kubectl get servicemonitors.monitoring.coreos.com -A
kubectl get sriovnetworknodepolicies.sriovnetwork.openshift.io -A
kubectl get sriovnetworks.sriovnetwork.openshift.io -A
kubectl get dpuflavors.provisioning.dpu.nvidia.com -A
```

## Docs to review first

Start with:

- `docs/fips-140-alignment.md`
- `docs/README.md`
- `docs/architecture.md`
- `docs/architecture-hld.md`
- `docs/architecture-lld.md`
- `docs/repository-structure.md`
- `docs/overlay-ownership-rules.md`
- `docs/networking-sriov-dpu-overlay-design.md`

## Package intent

This repository models a secure SDS management and realization plane.

The package is meant to read as an architectural decision record implemented in Git:

- base layers define structure and common intent
- overlays define site-owned realization
- sync waves define the operational dependency chain
- storage runtime layers stay explicit so backend behavior can be reviewed independently

The goal is not minimalism for its own sake. The goal is clarity of ownership, explicit operational intent, and controlled evolution without structural drift.


## Third-Party Components

See [THIRD_PARTY.md](./THIRD_PARTY.md) for details.


## Trademarks

NVIDIA, CUDA, GPUDirect, DOCA, BlueField and related marks are trademarks
of NVIDIA Corporation.

All other trademarks are the property of their respective owners.

This project is not affiliated with or endorsed by NVIDIA Corporation.



## Disclaimer

These repositories represent my personal reference architectures and open-source contributions.

They are not official NVIDIA, WEKA, NetApp, or other vendor products.
