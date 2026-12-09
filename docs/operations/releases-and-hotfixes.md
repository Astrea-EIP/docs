---
title: Release Cadence and Hotfixes
sidebar_position: 6
description: When to upgrade each environment, how to roll out a new version, and how to ship a fix without the features merged since the deployed tag.
---

# Release Cadence and Hotfixes

## Purpose

This page answers three questions:

- How do we roll out a new version without breaking things for users?
- How often do we upgrade `preprod`, demo environments and `prod`?
- How do we ship only a fix when `main` already holds features we do not want to deploy yet?

It builds on [Release Flow](../workflows/release-flow.md),
[Auto-Tagging](../workflows/auto-tag.md) and [Promotion Flow](./promotion-flow.md).

## How images are actually published

The hotfix procedure depends on how CI publishes images, so this is the
starting point. `api-back`, `app-web` and `core-moteur` share the same setup:

| Step | Workflow | Trigger |
| --- | --- | --- |
| Compute and push the next `vX.Y.Z` tag | `auto-tag.yml` | push to `main` only |
| Build and push `ghcr.io/astrea-eip/<image>:<tag>` and `:latest` | `publish-image.yml` | end of a successful **Auto Tag** run, or a **manual run** (`workflow_dispatch`) |

Consequences:

- `publish-image.yml` only publishes a commit that carries a tag
  (`git describe --tags --exact-match`). Otherwise it does nothing.
- **Pushing a tag by hand does not publish an image.** There is no
  `push: tags` trigger. A tag created outside `main` needs a manual run of
  **Publish Image** on that tag.
- Every publish also moves `:latest`. Environments never use `:latest`: they
  pin a tag in `deploy-orchestration/environments/*.yml`, so this is harmless,
  but do not rely on `:latest` anywhere.
- `core-moteur` also has `release.yml`, triggered by any `v*` tag push, which
  attaches `AstreaEngine.dll` to a GitHub Release. That one does run on a
  hotfix tag without extra steps.

## Rolling out a new version

### Today

Deployment is manual: update `environments/<env>.yml` through a pull request,
render `.env`, then `docker compose -f docker-compose.prod.yml --env-file .env up -d`
on the server (see the `deploy-orchestration` README). Compose only recreates
the containers whose image changed, so users see a few seconds of downtime per
service.

### Which strategy to use

| Situation | Strategy |
| --- | --- |
| `preprod` (no real users) | Plain `up -d` restart. A few seconds of downtime is fine. |
| `prod`, fix or feature without data migration or breaking API change | **Blue-green**: start the new version next to the old one, switch traffic once its health check is green, then stop the old one. No visible downtime. |
| `prod`, data migration or API change that breaks the installed mobile app | **Announced maintenance window**, with a maintenance page on the web side. |
| Large user base, risky feature | **Canary / progressive rollout** (a share of users first) or feature flags. Too heavy for a demo or a pilot; reconsider for the beta testers. |

Blue-green needs the reverse proxy (Caddy) and the deploy workflow
(`deploy-orchestration#34`), which do not exist yet. Until then, `prod` is
upgraded with a plain restart at a quiet time.

The API is served under `/v0`. A change that would break the published mobile
app should go under a new prefix (`/v1`) while `/v0` keeps working, rather
than forcing a maintenance window.

## Release cadence

| Environment | When | Content |
| --- | --- | --- |
| `preprod` | End of every sprint (about every two weeks) | Latest tags of `api-back`, `core-moteur` and `app-web`, so the sprint review runs on an up-to-date `preprod`. |
| `preprod` | As soon as it is ready | Hotfixes that unblock something. No need to wait for the end of the sprint. |
| Demo and `prod` | Only before milestones (demos, juries, the Lille pilot) | A `preprod` state that has been validated. |

**Freeze before a milestone.** About one week before a demo, jury or pilot
date, the versions for that environment are frozen. Work continues on `main`
and in `preprod`, but the milestone environment only receives hotfixes
(procedure below) until the date has passed.

## Shipping a fix without the latest features

### The situation

`preprod` runs `api-back` `v0.10.1`. Since then, a feature was merged to
`main` (auto-tagged `v0.11.0`). A bug is found in `v0.10.1`, and the fix must
ship without the feature.

The fix goes from the **deployed tag**, not from `main`.

### When a hotfix branch is the right tool

Only when `main` holds a `feat` (or breaking) commit since the deployed tag,
that is, when the latest tag on `main` has a higher minor or major version
than the deployed one. If `main` only holds fixes since then, deploy the
latest tag of `main` instead: it is what the hotfix would contain anyway.

This rule also avoids a tag collision. `auto-tag.yml` computes the next
version from the tags reachable from `main` and silently skips a tag that
already exists. If a hotfix created `v0.10.2` while `main` was still on
`v0.10.x`, the next fix on `main` would compute `v0.10.2` too, be skipped, and
publish no image.

### Procedure

1. **Fix `main` first, as usual.** Open a `fix/<issue-id>-...` branch from
   `main`, with a `fix(scope): ...` commit, and merge the pull request after
   review and green CI. `main` gets its own tag and image (for example
   `v0.11.1`). This keeps the fix from being lost at the next sprint upgrade.

2. **Create the hotfix branch from the deployed tag** and bring the fix over.
   The branch follows the naming rules; the hotfix version goes in the
   description.

   ```bash
   git fetch --tags origin
   git switch -c fix/<issue-id>-hotfix-v0.10.2 v0.10.1
   git cherry-pick -x <fix-commit>
   # The fix was merged with a merge commit: pick the commit(s) from the
   # fix branch, or the merge commit with `git cherry-pick -x -m 1 <merge-commit>`.
   ```

   Resolve any conflict, then build and run the tests locally: CI only runs
   on pull requests and pushes to `main`, so nothing checks this branch for
   you.

3. **Tag and push** the branch and the tag (needs write access to the
   repository).

   ```bash
   git tag v0.10.2
   git push origin fix/<issue-id>-hotfix-v0.10.2 v0.10.2
   ```

   Pick the next patch of the **deployed** line (`v0.10.1` gives `v0.10.2`),
   and check that it does not exist yet: `git ls-remote --tags origin v0.10.2`
   must print nothing.

4. **Publish the image by hand**, since a pushed tag does not trigger
   **Publish Image**:

   ```bash
   gh workflow run publish-image.yml --repo Astrea-EIP/api-back --ref v0.10.2
   ```

   Or in GitHub: **Actions > Publish Image > Run workflow**, then choose the
   tag `v0.10.2` in the branch/tag selector. Wait for the run to be green:
   `ghcr.io/astrea-eip/api-back:v0.10.2` then exists (and `:latest` now points
   to it, which does not matter, see above).

5. **Deploy it.** In `deploy-orchestration`, open a pull request that sets
   `version: v0.10.2` for the service in `environments/preprod.yml`, wait for
   the validation workflow, merge, then roll out as described above. Promote
   to `prod` through the [Promotion Flow](./promotion-flow.md) if needed.

6. **Do not merge the hotfix branch back into `main`.** The fix is already
   there (step 1). Merging would make `v0.10.2` reachable from `main` and can
   confuse the next tag computation. Keep the branch for traceability, and
   link the hotfix tag and the `main` pull request in the issue.

When the fix cannot wait for step 1 (for example during a demo), do steps 2
to 5 first, then open the `main` pull request right after with the same
commit. Do not leave a hotfix that only lives on its branch: the next sprint
upgrade from `main` would bring the bug back.

### Engine fixes

`api-back` builds against the `core-moteur` version pinned in its
`engine-version.txt`. A fix in the engine library that `api-back` needs is two
hotfixes: one in `core-moteur`, then one in `api-back` that also updates
`engine-version.txt` to the new engine tag. A fix limited to the routing
graph or GraphHopper settings only needs the `core-moteur` hotfix, since its
tag also drives the `graphhopper` image.

## Alternative: feature flags

Instead of hotfix branches, an unfinished feature can be merged behind a flag
that is off by default (for example a configuration value such as
`Features__NewThing=false` read by `api-back`, or a setting in the `app-web`
environment files). `main` then always stays deployable, and a fix ships
through the normal flow.

It is cleaner in the long run but requires discipline: every feature needs
its flag, both states must be tested, and flags must be removed once the
feature is live. At the team's current size, hotfix branches are enough;
flags are worth adopting for large features that span several sprints.

## Validation checklist

- Each environment pins tags, never `:latest`, a branch or a commit.
- `preprod` is upgraded at least once per sprint.
- Milestone environments are frozen about a week before the date.
- A hotfix starts from the deployed tag, is published by a manual
  **Publish Image** run, and its fix is also on `main`.
- Hotfix branches are never merged back into `main`.
