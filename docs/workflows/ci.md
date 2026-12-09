---
title: Continuous Integration
sidebar_position: 1
description: Required CI checks, branch protection expectations, and failure handling rules.
---

# Continuous Integration

## Purpose

This page defines the minimum CI requirements that protect `main` and maintain delivery quality, and lists what each repository actually runs.

## Rules

- CI is mandatory for every pull request.
- Required checks must block merges when they fail.
- `main` must never accept changes that fail required validation.
- CI must remain focused, reliable, and fast enough for normal team usage.

## Required checks

Application repositories should cover, with the tools of their stack:

- lint or static analysis, including formatting
- type check (or a build that type-checks)
- tests
- build

Additional checks may be added when they provide concrete value, such as contract checks or targeted integration tests.

## CI per repository

Each workflow runs on pull requests to `main` and on pushes to `main`, in a single job named `ci`.

| Repository | Workflow | Steps |
| --- | --- | --- |
| `app-web` | `CI - app-web` | `pnpm install --frozen-lockfile`, `pnpm lint`, `pnpm type-check`, `pnpm test --watch=false`, `pnpm build` (Node 22) |
| `api-back` | `CI - api-back` | builds the `core-moteur` engine at the tag pinned in `engine-version.txt`, `dotnet format --verify-no-changes`, build, checks that `docs/api.json` (OpenAPI) is up to date and lints it with Redocly, tests, `dotnet publish` (.NET 8, `global.json`) |
| `core-moteur` | `CI - core-moteur` | builds `lib/AstreaEngine.csproj`, starts GraphHopper on the Nantes test map, `dotnet test tests` |
| `app-mobile` | `CI - app-mobile` | `flutter pub get`, `flutter analyze`, `dart format --set-exit-if-changed .`, `flutter test` (Flutter 3.44.4) |
| `docs` | `CI - docs` | `pnpm tokens:validate`, checks that the generated design tokens are up to date, `pnpm build` (broken links fail the build) |
| `deploy-orchestration` | `Validate environments` | `scripts/validate_env.py` on both environment files, only on pull requests that change `environments/*.yml` |

## Other workflows

| Workflow | Repositories | Trigger | Role |
| --- | --- | --- | --- |
| `Auto Tag` | `api-back`, `app-web`, `app-mobile`, `core-moteur` | push to `main`, manual | Next semantic tag, see [Auto-Tagging](./auto-tag.md) |
| `Publish Image` | `api-back`, `app-web`, `core-moteur` | end of a successful `Auto Tag` run, manual | Builds and pushes `ghcr.io/astrea-eip/<image>:<tag>` and `:latest` for a tagged commit; does nothing on an untagged commit. `core-moteur` publishes the `graphhopper` image, with the routing graph built in CI. |
| `Build and Release` | `core-moteur` | push of a `v*` tag | Attaches `AstreaEngine.dll` to a GitHub Release |
| `Build GraphHopper image` | `core-moteur` | push to `main` touching `graphhopper/**`, manual | Checks that the GraphHopper image builds; publishes nothing |
| `Check engine version` | `api-back` | every Monday 06:00 UTC, manual | Opens a pull request when `core-moteur` has a newer tag than `engine-version.txt` |
| `Project Automation` | `api-back`, `app-web`, `app-mobile`, `core-moteur` | issues, review requests | See [Project Automation](./project-automation.md) |
| `Notify Teams on failure` | all repositories | failure of the workflows listed in each file | Posts an alert in the Teams "Alertes CI" channel; nothing on success |
| `Notify deployment change` | `deploy-orchestration` | push touching `environments/*.yml` | Logs the change only |

Dependabot is configured in every repository (`.github/dependabot.yml`); its pull requests go through the same CI and review rules.

## Branch protection

`main` is protected by a repository ruleset named `protect-main` in every repository:

- no deletion and no force push
- changes only through a pull request, with **1 approving review** and **all review threads resolved**
- **merge commit only**: squash and rebase merges are refused
- required status check `ci`, and the branch must be up to date with `main` before merge (`deploy-orchestration` has no required check, because its validation only runs when environment files change)
- organization owners can bypass these rules; this is for emergencies only

## Failure handling

- Fix the pull request before merge when a required check fails.
- Do not bypass CI for normal development work.
- Treat flaky required checks as infrastructure defects that must be corrected.
- A failure on `main` (CI, `Auto Tag`, `Publish Image`) raises a Teams alert: whoever merged checks it first.

## Validation checklist

- Every source repository has a blocking CI workflow.
- Required checks are documented and enforceable.
- `main` remains stable because CI gates merges.
