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
# GitOps implementation guidelines

## Intent

This document records the mandatory implementation style for this package.

The goal is to keep the repository readable as architecture implementation rather than generated output, release notes, or a pile of disconnected YAML.

## General design rules

The repository is organized around clear ownership.

- shared services own common control-plane capabilities
- observability owns the common telemetry foundation
- infrastructure modules own substrate lifecycle and registration boundaries
- storage deployments own backend-specific runtime activation
- overlays express validated runtime choices without polluting the shared base

## Commenting rules

Comments are mandatory where they help the reader understand why the file exists and what operational boundary it enforces.

Good comments answer one of these questions:

- what layer owns this file
- why this object belongs in this module
- why a value belongs in base instead of an overlay
- what boundary this object enforces
- what a downstream layer is expected to consume

Avoid historical language such as fixed, corrected, now uses, or compared to previous.

## Base versus overlay rules

The shared base owns:

- structure
- object composition
- neutral defaults
- stable package posture

Overlays own:

- validated runtime pins
- backend-specific service posture
- qualified network choices
- release-specific runtime values
- deployment-specific patches

## Shared services and observability

Modules under `shared-services/` and `observability/` are installed once for the platform and do not use overlays.

Consumer modules should integrate with those services without redefining their shared control-plane posture.
