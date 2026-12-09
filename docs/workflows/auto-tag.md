---
title: Auto-Tagging
sidebar_position: 2
description: Semantic version bump rules, first tag handling, and safeguards for merge-triggered tag generation.
---

# Auto-Tagging

## Purpose

This page defines the standard semantic tagging workflow used after pull requests are merged.

## Rules

- Auto-tagging runs on every push to `main` (in practice, every merged pull request), and can be started by hand from the Actions tab.
- It runs in `api-back`, `app-web`, `app-mobile` and `core-moteur` (`.github/workflows/auto-tag.yml`, identical in the four repositories). `deploy-orchestration` and `docs` are not tagged.
- The workflow reads commit subjects only.
- Commit bodies are ignored to avoid false positives.
- When no release tag exists, `v0.0.0` is used as the starting point, so the first tag is `v0.0.1`, `v0.1.0` or `v1.0.0`.
- The workflow checks for existing tags before creating a new one.
- The tag is created and pushed by `github-actions` on the merged commit.

## Bump rules

| Commit subject match | Result |
| --- | --- |
| `type!:` or `type(scope)!:`, any type | Major bump |
| `feat(...)` or `feat:` | Minor bump |
| `fix(...)` or `fix:` | Patch bump |
| otherwise | No version bump |

## Procedure

1. Fetch all tags.
2. Determine the latest tag reachable from `main` (`git describe --tags --abbrev=0`), or default to `v0.0.0` when none exists.
3. Read commit subjects since that tag. Merge commit subjects (`Merge pull request ...`) never cause a bump: the commits of the merged branch do.
4. Compute the highest required bump.
5. Calculate the next semantic version.
6. Skip, without failing, if the computed tag already exists locally or on `origin`.
7. Create and push the new tag.
8. In `api-back`, `app-web` and `core-moteur`, a successful run starts **Publish Image** (see [CI](./ci.md)), which publishes the images for the new tag.

## Safeguards

- Avoid verbose logs; print only the computed decision and key context.
- Ignore commit bodies entirely.
- Use full tag fetch to avoid stale calculations.
- On collision, skip the tag rather than attempting unsafe recovery. The run stays green and only logs `Tag vX.Y.Z already exists`, so no image is published for that merge. This can happen after a tag was created by hand outside `main`, for example for a hotfix.

## Validation checklist

- The first release works without manual tag bootstrapping.
- Breaking changes are detected only through the commit header `!` marker.
- The workflow does not create duplicate tags.
- A merge that only holds `docs`, `chore`, `test`, `refactor` or `ci` commits creates no tag and publishes no image.
