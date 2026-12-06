---
title: Promotion Flow
sidebar_position: 4
description: Controlled promotion process from preprod to prod with validation and traceability requirements.
---

# Promotion Flow

## Purpose

This page defines the standard flow used to promote validated versions from preproduction to production.

## Rules

- Production promotion must be controlled and repeatable.
- Promotion must copy validated versions from `preprod` to `prod`.
- Production must not diverge from approved promotion history without explicit incident handling.

## Procedure

1. Confirm the desired versions are stable in `preprod`.
2. Open a pull request that copies the selected `version` values from `preprod` to `prod`.
3. Validate the resulting production configuration.
4. Merge the promotion change with full traceability.

## Updating the map

The routing graph (OSM extract and GraphHopper profiles) is built when `core-moteur` publishes an image, never on a server. Updating the map is therefore a normal version change:

1. Publish a new `core-moteur` version tag. Its publish workflow downloads the OSM extract, imports the graph, smoke-tests the image (no mount, no OSM file, a `foot` route) and only then pushes `ghcr.io/astrea-eip/graphhopper:<tag>`. A failed import or smoke test publishes nothing.
2. Change the `core-moteur` version to that tag in `environments/preprod.yml` through a pull request, and validate it in preprod. This one entry also selects the `graphhopper` image.
3. Promote it to `prod` with the procedure above.

The image's OCI labels give the `core-moteur` tag, the GraphHopper version and the date and MD5 of the OSM extract. Details: `docs/promotion.md` in `deploy-orchestration`.

## Validation checklist

- `prod` reflects a known good `preprod` state.
- Promotion is auditable through repository history.
- The process does not introduce manual version drift.

## GitHub Environments

`deploy-orchestration` declares two GitHub Environments, `preprod` and `prod`, matching the two `environments/*.yml` files.

- `preprod` has no additional protection — promotion into it follows the standard pull request rules.
- `prod` requires approval from at least one of the three organization owners before a deployment tied to it can proceed.
- Neither environment currently holds custom secrets — the validation workflow only uses the default `GITHUB_TOKEN`. They exist as the scoping point for future deployment credentials, so a secret added later is automatically gated by the right environment's reviewers instead of being repo-wide.
