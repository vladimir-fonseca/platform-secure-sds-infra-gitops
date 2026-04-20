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
# KubeVirt as the virtual machine control plane

This document explains how KubeVirt should be read in `platform-secure-sds-infra-gitops`.

KubeVirt is the virtual machine execution substrate for the VM backend family in this repository. It extends Kubernetes with VM-native APIs so that virtual machines become declarative resources reconciled through the same GitOps path as the rest of the platform.

This document separates three things clearly:

- what KubeVirt can do in general
- what this repository actually implements today
- what still requires site-specific or scope-expanding work

## 1. What KubeVirt actually does

KubeVirt introduces Kubernetes custom resources that represent virtual machines, their runtime state, and their attached storage and networking.

### Core components

| Component | Purpose | Status in this repository |
|---|---|---|
| `VirtualMachine` | Declarative VM object with desired power state and template | Implemented |
| `VirtualMachineInstance` | Running instance derived from the VM template | Implemented at runtime when VMs start |
| KVM/libvirt on worker nodes | Hypervisor runtime used by KubeVirt | Required by this package |
| `NetworkAttachmentDefinition` | Secondary network attachment consumed by VMs through Multus | Consumed through the networking layer, not owned by KubeVirt |
| CDI | Containerized Data Importer for image import and cloning | Not implemented in this repository |
| `DataVolume` | Declarative disk import/clone object managed by CDI | Not implemented in this repository |

### Operational flow

- Git defines a `VirtualMachine`
- Argo CD reconciles the VM manifest
- KubeVirt creates or updates a `VirtualMachineInstance`
- Multus attaches any required secondary interfaces
- the target node runs the VM through KVM/libvirt
- Kubernetes and KubeVirt continue to manage lifecycle and health

This means the VM becomes another reconciled workload, but one with virtualization semantics instead of container semantics.

## 2. What this repository actually implements today

In `platform-secure-sds-infra-gitops`, KubeVirt is used as the VM execution substrate for these backends:

- `netapp-dataontap`
- `vm-sds-generic`
- `linux-vm-generic`
- `ubuntu-vm`
- `redhat-fedora-vm`

The package implements:

- the KubeVirt control-plane installation under `platform/base/kubevirt/`
- VM definitions under `storage-deployments/base/vm-backends/`
- SR-IOV, Multus, Whereabouts, IPVLAN, and MACVLAN consumption through `networking/`
- site-owned composition through `overlays/site-default/`

The package does **not** currently implement:

- CDI
- `DataVolume` objects
- a VM image import pipeline
- cloud-init bootstrapping
- persistent golden image lifecycle

Every VM backend in the current package uses `containerDisk`, not `DataVolume`.

That distinction matters operationally. The repository supports VM lifecycle and attachment patterns today, but it does **not** yet provide a production-grade VM image ingestion workflow.

## 3. Two ways KubeVirt is commonly used

### Model A — run VMs inside an existing Kubernetes cluster

This is the broad KubeVirt operating model.

```text
Cluster
 ├─ control-plane
 ├─ worker-node-1
 ├─ worker-node-2
 └─ kubevirt schedules vm-01 on a worker node
```

A common KubeVirt pattern outside this repository is:

1. import a guest image through CDI and a `DataVolume`
2. define a `VirtualMachine`
3. attach networks and disks
4. start the VM

That pattern is technically valid KubeVirt YAML, but it is **not** the path implemented in this package today because CDI is not deployed here.

### Model B — provide a managed substrate for appliance-style or infrastructure VMs

This is the model that matters most for this repository.

KubeVirt provides a managed virtualization substrate for workloads that are not Kubernetes-native but still need to live inside the same GitOps and policy framework.

Examples in this package:

- VM-oriented storage systems such as NetApp Data ONTAP
- generic Linux utility VMs
- Ubuntu or Red Hat / Fedora VM patterns
- future appliance-style service VMs adjacent to storage systems

In this model, Kubernetes does not replace the guest runtime. Kubernetes owns VM lifecycle, placement, networking, and attached storage, while the storage software or guest OS runs inside the VM.

## 4. How this fits `platform-secure-sds-infra-gitops`

The common control flow is:

```text
GitOps commit
   ↓
Argo CD
   ↓
Kustomize
   ↓
KubeVirt
   ↓
VirtualMachine objects
   ↓
VirtualMachineInstances on approved nodes
```

The repository separates responsibilities deliberately:

- `platform/base/kubevirt/`
  - owns the KubeVirt control-plane installation and shared VM substrate
- `storage-deployments/base/vm-backends/`
  - owns backend-specific VM definitions and runtime intent
- `networking/`
  - owns networking capabilities consumed by VMs
- `storage-node-orchestration/`
  - owns backend binding and node-pool intent where VM backends still need explicit host placement rules

That means KubeVirt is the virtualization lifecycle boundary, while the storage deployment modules remain the place where backend-specific VM intent is expressed.

## 5. Important networking requirements

KubeVirt consumes the platform networking model rather than replacing it.

Typical VM networking needs in this package are:

- primary cluster network for control-plane reachability
- Multus for secondary attachments
- Net2 service-plane attachment for tenant and service access
- optional SR-IOV-backed Net1 attachment where the backend is explicitly designed to use it
- secondary IPAM through Whereabouts when multiple interfaces need routable addresses

Typical layout in this package:

```text
Primary pod network
   └─ Kubernetes control traffic

Net2 secondary network
   └─ tenant / service access for VMs

Net1 secondary network
   └─ high-performance storage path for approved backends only
```

Architectural rules remain explicit:

- Net1 is the only plane that consumes SR-IOV
- Net2 is the routable customer and tenant TCP plane
- interface composition belongs in overlays, not in parent module names
- `NetworkAttachmentDefinition` objects are owned by Multus/CNI layers and consumed by VM backends

## 6. Storage and disk bootstrapping

KubeVirt itself does not define the guest OS. It consumes prepared images and attached volumes.

### What the package uses today

Current VM backends use:

- `containerDisk` for boot media
- optional direct device or NVMe passthrough where the backend requires it
- site overlays for placement and network composition

### What is not yet in scope

This package does not currently deploy:

- CDI
- `DataVolume`
- cloud-init bootstrap volumes
- a persistent image-import workflow

So while the following are valid KubeVirt patterns in general, they should be read as future extension paths rather than current package capabilities:

- `DataVolume` imports of QCOW2 or raw images
- cloud-init guest customization
- clone-based image promotion workflows

## 7. Operational constraints that matter in this package

### KVM is a hard dependency

The KubeVirt custom resource in this repository sets:

- `useEmulation: false`

That means VM execution requires real hardware virtualization support on the target node. If `/dev/kvm` is not available, VMs will fail to start.

This is one of the most important operational constraints in the package and should be treated as a first validation gate for any site.

### Operator availability is not HA by default

The current KubeVirt operator values use a single replica.

That means:

- existing running VMs can continue to run if the operator goes down
- creation of new VMs becomes unavailable during that outage window
- lifecycle operations that depend on the operator are impaired

That is acceptable for a development baseline, but it should not be mistaken for a hardened HA posture.

## 8. Why KubeVirt is still powerful here

Even with the scope boundaries above, KubeVirt gives Kubernetes control over VM lifecycle without requiring those workloads to become container-native.

Capabilities provided by the package today include:

- declarative VM creation
- consistent power-state control through `runStrategy`
- GitOps-based lifecycle management
- policy enforcement through Kyverno and related platform controls
- secondary networking through Multus and the CNI stack
- backend-specific VM shapes for NetApp and generic Linux VM patterns

Conceptually, this gives the package a cloud-like VM control plane embedded directly inside Kubernetes.

## 9. Common pitfalls

KubeVirt deployments often fail for a few repeatable reasons.

### Missing hardware virtualization support

With `useEmulation: false`, any node without hardware KVM support will fail VM scheduling or startup.

### Assuming CDI exists when it does not

Operators familiar with KubeVirt often expect `DataVolume` and CDI to be present. They are not part of this package today. The implemented boot path is `containerDisk`.

### Assuming cloud-init is available by default

The current repository does not use cloud-init volumes in the VM backend templates. Sites that need guest bootstrap data must add it deliberately.

### Treating `containerDisk` as a production image pipeline

`containerDisk` is acceptable for lightweight and proposal-grade VM shapes, but it is not a substitute for a persistent, promoted image lifecycle.

### Forgetting SR-IOV and node prerequisites

VM backends that depend on Net1 or high-performance interfaces still rely on the networking layer to have configured the VF and attachment model correctly.

## 10. Production pattern for this package

For serious deployment, the recommended pattern is:

```text
Management cluster
   ├─ Argo CD
   ├─ KubeVirt
   ├─ networking stack
   ├─ Vault / ESO / cert-manager
   ├─ observability
   └─ policy and GitOps control plane

VM backends
   ├─ NetApp Data ONTAP
   ├─ generic VM SDS patterns
   ├─ Linux utility VMs
   └─ future appliance-style VM integrations
```

Production-hardening work beyond the current package should include:

- CDI enablement
- persistent image import and promotion
- cloud-init patterns where needed
- HA posture review for the KubeVirt operator
- site-qualified SR-IOV and passthrough device maps

## 11. Bottom line

The KubeVirt document should be read with a precise scope boundary:

- the repository **does** implement KubeVirt as the VM substrate
- the repository **does not yet** implement CDI, `DataVolume`, or cloud-init workflows
- the repository **does** implement VM backend shapes and networking consumption
- hardware KVM support is mandatory because emulation is disabled

That is the current technical reality of `platform-secure-sds-infra-gitops`.
