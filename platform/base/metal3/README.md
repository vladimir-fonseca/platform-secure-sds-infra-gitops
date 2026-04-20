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
# metal3

This platform layer installs the Metal3 control plane. The base owns generic host provisioning and storage-node onboarding boundaries. Overlays qualify deployment posture without polluting the shared base.
