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
# Metal³ as the bare-metal control plane

This document explains how Metal³ should be read in `platform-secure-sds-infra-gitops`.

Using Metal³ to provision Kubernetes nodes is essentially using Kubernetes itself as the bare-metal control plane. Metal³ integrates Ironic, the OpenStack Bare Metal service, with Kubernetes so that physical machines become declarative resources managed through the same GitOps and reconciliation model as the rest of the platform.

This document separates three things clearly:

- what Metal³ can do in general
- what this repository actually implements today
- what still requires site-specific or scope-expanding work

## 1. What Metal³ actually does

Metal³ introduces Kubernetes custom resources that represent physical servers and their provisioning lifecycle.

### Key components

| Component | Purpose | Status in this repository |
|---|---|---|
| `BareMetalHost` | Represents a physical server and its lifecycle state | Conceptual model described, not instantiated in the package |
| Ironic | Provisions operating systems on bare metal | Required dependency of the Metal³ control plane |
| Ironic Inspector | Discovers hardware facts and inventory details | Required dependency of the Metal³ control plane |
| Cluster API Provider Metal3 (CAPM3) | Connects bare-metal provisioning to Kubernetes cluster lifecycle | Not implemented in this repository |
| Image and bootstrap data | Bootstraps the node into its intended role | Site-owned input, not bundled in this package |

### Provisioning flow

In the broad Metal³ operating model:

1. a server boots through PXE or virtual media
2. Ironic inspects the hardware and records inventory details
3. Kubernetes creates or reconciles a `BareMetalHost`
4. the `BareMetalHost` becomes `Available`
5. a higher-level controller binds the host to a role or a cluster lifecycle object
6. the OS image is deployed
7. the node boots and joins its intended workload domain

That is the general Metal³ model. The repository implements the control-plane side of that model, not the per-host registration payloads.

## 2. Two ways Metal³ expands Kubernetes

Metal³ supports two broad operating models.

### Model A — Add nodes to an existing cluster

In this model, Metal³ acts as the node lifecycle manager for a cluster that already exists.

```text
Cluster
 ├─ control-plane
 ├─ worker-node-1
 ├─ worker-node-2
 └─ metal3 provisions worker-node-3
```

A common Metal³ pattern outside this repository is:

1. register a server as a `BareMetalHost`
2. attach bootstrap image and BMC credentials
3. provision the OS
4. attach the host to a node role or cluster node lifecycle

Example `BareMetalHost`:

```yaml
apiVersion: metal3.io/v1alpha1
kind: BareMetalHost
metadata:
  name: worker-03
  namespace: metal3
spec:
  online: true
  bootMACAddress: "52:54:00:aa:bb:cc"
  bmc:
    address: ipmi://192.168.10.21
    credentialsName: worker-03-bmc-secret
  image:
    url: http://images.local/ubuntu-22.04-k8s.qcow2
    checksum: http://images.local/ubuntu-22.04-k8s.qcow2.md5
```

Lifecycle:

`register → inspect → available → provisioning → provisioned`

### Model B — Create new Kubernetes clusters

This is the Cluster API path.

Metal³ can be used from a management cluster to provision entire child clusters on bare metal.

```text
Management Cluster
      │
      │ Cluster API
      ▼
Child Cluster
 ├─ control-plane-1
 ├─ control-plane-2
 ├─ control-plane-3
 └─ worker nodes
```

That broader model uses:

- Cluster API
- CAPM3
- Metal3
- Ironic

and objects such as:

- `Cluster`
- `KubeadmControlPlane`
- `MachineDeployment`
- `Metal3Cluster`
- `Metal3Machine`

Those objects are valid examples of the wider Metal³ ecosystem, but they are **not** deployed by this package.

## 3. What this repository actually implements today

`platform-secure-sds-infra-gitops` uses Metal³ primarily as the bare-metal lifecycle and onboarding control plane for storage-capable infrastructure.

The package implements:

- the Metal³ control-plane installation under `platform/base/metal3/`
- policy and onboarding guardrails
- integration with the broader GitOps and platform control model

The package does **not** currently implement:

- per-host `BareMetalHost` objects
- BMC credential `Secret` objects for actual servers
- provisioning image inventories for site hardware
- Cluster API / CAPM3
- `Machine`, `Metal3Machine`, `Metal3Cluster`, or `KubeadmControlPlane` objects
- a packaged Ironic network, DHCP, TFTP, or image-cache posture

That means the repository delivers the Metal³ control-plane layer, but host registration and provisioning data remain site-owned.

## 4. How this fits `platform-secure-sds-infra-gitops`

The practical control flow in this repository is:

```text
GitOps commit
   ↓
Argo CD
   ↓
Metal3 control-plane resources and policy
   ↓
Ironic
   ↓
bare-metal servers
   ↓
storage node onboarding
   ↓
storage node orchestration
```

The package keeps the layer boundaries explicit:

- `platform/base/metal3/`
  - owns the Metal³ control-plane installation and shared bare-metal lifecycle boundary
- `inventory/`
  - owns platform classification and node-class semantics
- `storage-node-orchestration/`
  - owns node pool assignment and backend binding for onboarded hosts
- `storage-deployments/`
  - owns backend activation after hosts have been classified and assigned

So Metal³ is the physical lifecycle boundary, not the full end-to-end host data source.

## 5. Important networking requirements

Metal³ depends on multiple infrastructure networks being defined clearly and kept separate.

At minimum:

- PXE or provisioning network
- BMC network
- management network
- tenant or workload-facing networks

Typical layout:

```text
Management VLAN
   ├─ Metal3
   ├─ Ironic
   └─ Argo CD

Provisioning VLAN
   └─ PXE boot / image delivery

BMC VLAN
   └─ IPMI / Redfish

Tenant or workload VLANs
   └─ Kubernetes nodes and service traffic
```

For this repository specifically, the higher-level platform model maps these concerns into:

- out-of-band management and BMC access
- provisioning reachability for Metal³ and Ironic
- storage networking through the platform networking layers
- site-specific overlay ownership for actual network values

## 6. Image bootstrapping

Metal³ deploys node images.

Typical formats include:

- `qcow2`
- `raw`
- `iso`

Node images usually contain:

- an approved base OS such as Ubuntu or RHEL-derived distributions
- container runtime and bootstrap tooling when the node is intended to join Kubernetes
- cloud-init or equivalent bootstrap support when that pattern is used
- platform agents required by the target environment

For this storage platform specifically, the important point is not GPU driver preload. The important point is that the image must match the role the host is being onboarded into:

- a storage-capable host image
- a node image suitable for the target workload domain
- any site-qualified firmware, driver, or agent requirements

## 7. Why Metal³ is powerful

Metal³ gives Kubernetes lifecycle control over bare metal.

Capabilities include:

- OS installation
- hardware discovery
- node replacement
- reprovisioning
- scale-out of physical capacity
- declarative infrastructure change through Git

Conceptually, this makes Metal³ feel like a cloud instance control plane for on-prem hardware.

## 8. How platform teams use this pattern

The common pattern is:

```text
Management cluster
   ├─ Argo CD
   ├─ Metal3
   ├─ Vault
   ├─ observability
   └─ GitOps control plane

Bare-metal infrastructure
   ├─ storage-capable hosts
   ├─ platform nodes
   └─ future workload-specific pools
```

The package then uses onboarding and orchestration layers to turn provisioned hosts into backend-capable node pools.

## 9. Common pitfalls

Metal³ deployments often fail for a few repeatable reasons.

### Assuming the control plane is the same as host onboarding data

This package installs the control-plane layer for Metal³, but it does not include site-specific `BareMetalHost`, BMC credential, or image inventory objects. Those must be supplied by site overlays or operational workflows.

### Missing Ironic infrastructure posture

Metal³ depends on Ironic, and practical provisioning still requires a working provisioning network, DHCP or equivalent boot path, BMC access, and image hosting. The package does not bundle that full site infrastructure posture.

### Assuming Cluster API is present

The broader Metal³ ecosystem often includes Cluster API and CAPM3. This package does not deploy those CRDs or controllers, so CAPM3 YAML examples should be read as ecosystem context, not as current package capability.

### Single-replica control-plane posture

The current Metal³ operator values use a single replica. That is acceptable for a development baseline, but it is not a hardened HA operating posture.

### Hardware heterogeneity

Different servers often require different BIOS, RAID, NIC, boot-mode, or firmware handling. Metal³ does not remove the need for a clean hardware qualification model.

## 10. Production pattern for this package

For serious deployment, the recommended pattern is:

```text
Management cluster
   ├─ Argo CD
   ├─ Metal3
   ├─ Vault
   ├─ observability
   ├─ policy and GitOps control plane
   └─ site-owned Ironic network posture

Site-owned onboarding data
   ├─ BareMetalHost objects
   ├─ BMC credentials
   ├─ image references
   └─ per-host provisioning metadata

Storage platform layers
   ├─ inventory
   ├─ storage-node-orchestration
   └─ storage-deployments
```

Provisioning becomes GitOps-driven only when the site also provides the per-host and per-network inputs that the control plane consumes.

## 11. Bottom line

The Metal³ document should be read with a precise scope boundary:

- the repository **does** implement the Metal³ control-plane layer
- the repository **does not** currently implement CAPM3 or Cluster API
- the repository **does not** currently include site-owned `BareMetalHost` and BMC onboarding payloads
- the repository **does** provide the platform boundary where those site-specific additions belong

That is the current technical reality of `platform-secure-sds-infra-gitops`.
