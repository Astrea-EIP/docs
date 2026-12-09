---
title: Production
sidebar_position: 3
description: Rules for maintaining a stable production environment and restricting manual edits.
---

# Production

## Purpose

This page defines the stricter operational rules that apply to the production environment.

## Rules

- `prod` must remain stable and traceable.
- Free manual edits to production configuration are not allowed when a controlled promotion flow exists.
- Production versions must come from validated preprod state.

## Current state

`environments/prod.yml` still pins `v0.1.0` for every service. Those versions
have no published images, so prod cannot be deployed until versions validated
in preprod are promoted.

## Procedure

1. Validate candidate versions in `preprod`.
2. Run the production promotion flow.
3. Update `prod` only through the approved promotion mechanism.

## Validation checklist

- `prod` changes are traceable to validated preprod versions.
- Manual edits are avoided outside approved emergency procedures.
- The deployed state remains reproducible.
