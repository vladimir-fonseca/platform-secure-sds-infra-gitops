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
# platform

This module groups the platform layers for `platform-secure-sds-infra-gitops`.

The parent `platform` module exists so site overlays can be expressed at the module boundary instead of being scattered across unrelated top-level paths.

## Ownership

- `base/` defines the neutral composition for the `platform` module.
- `overlays/site-default/` is the site-specific entrypoint for the current development site.
- child modules keep their own `base/` and `overlays/site-default/` structure so ownership stays explicit.

The parent module does not replace child ownership. It composes child layers so site activation remains reviewable in one place.
