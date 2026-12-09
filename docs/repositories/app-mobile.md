---
title: app-mobile
sidebar_position: 2
description: Ownership, accepted changes, and documentation expectations for the mobile application repository.
---

# `app-mobile`

## Purpose

`app-mobile` owns the Astrea mobile application and platform-specific mobile delivery concerns.

## Rules

- Mobile UI, navigation, and platform integration belong here.
- Backend services and deployment state must not be implemented here.
- Mobile-specific setup and run instructions must remain local to the repository.

## Accepted changes

- Mobile features and screens
- Device-specific permissions and flows
- Mobile tests and build configuration
- Mobile documentation and onboarding notes

## Forbidden changes

- API business logic
- deployment environment mappings
- central contribution standards

## Local documentation expectations

`app-mobile` should maintain at least:

- `README.md`
- `CONTRIBUTING.md`
- `LICENSE`
- `docs/index.md`
- `docs/setup.md`
- `docs/architecture.md`

## Stack

Flutter (3.44.4 in CI). Design tokens come from `docs` and are synchronized
into `lib/core/design_tokens.dart` (see [Design tokens](../standards/design-tokens.md)).

## Related workflows

- CI: `flutter analyze`, `dart format --set-exit-if-changed .`, `flutter test`
- `Auto Tag` on merged `main`; no image is published and store delivery is not automated
- local documentation in `docs/` (`setup.md`, `architecture.md`, `design-tokens.md`)
