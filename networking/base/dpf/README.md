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
# dpf

This networking child module owns the BlueField-3 DPF control-plane objects and
operator installation for the BF-3-only DOCA-all posture used by this package.
The shared base captures the reviewed control-plane model. Site overlays patch
BFB selection, DPUCluster scale, and host selection without polluting the base.
