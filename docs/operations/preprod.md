---
title: Preprod
sidebar_position: 2
description: Rules for introducing and validating versions in the preproduction environment.
---

# Preprod

## Purpose

This page defines how versions are introduced into the preproduction environment.

## Rules

- `preprod` is the first environment to receive new validated tags.
- Changes to `preprod` must go through pull requests.
- Every version referenced in `preprod` must already exist as a Git tag.

## Procedure

1. Select the application versions to validate: the latest tags, usually at the end of each sprint.
2. Update `environments/preprod.yml` in `deploy-orchestration` through a pull request.
3. Wait for the `Validate environments` workflow, which checks that every tag exists.
4. Merge the pull request only after validation passes and review.
5. Deploy the new versions on the preprod server (manual for now, see [Deploy Orchestration](./deploy-orchestration.md)), then run the checks from the `deploy-orchestration` README.

Only `app-web`, `api-back` and `core-moteur` run on the server. The
`app-mobile` version records which mobile build to test against this
environment.

## Validation checklist

- `preprod` references only existing tags.
- The configuration matches the environment contract.
- The change remains traceable through pull request review.
- The server runs the versions in `environments/preprod.yml`, not `:latest`.
