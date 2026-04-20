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
# redhat-fedora-vm

This submodule owns the storage-node orchestration posture for the `redhat-fedora-vm` backend class.
It exists so VM-oriented backend classes remain visible in the orchestration layer even when
the site later chooses to patch scheduling, eligibility, or dedicated host selection.
