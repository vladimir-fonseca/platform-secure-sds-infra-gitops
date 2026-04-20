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
# appsets

Bootstrap points to `appsets/`, and the ApplicationSet generates one root Application per site.

Each generated root Application points to `apps/overlays/<site>` and preserves the reviewed
module-owned structure underneath that site root.
