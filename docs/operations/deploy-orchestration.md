---
title: Deploy Orchestration
sidebar_position: 1
description: Structure, validation model, and repository responsibility for deployment orchestration.
---

# Deploy Orchestration

## Purpose

This page defines the operational contract of the `deploy-orchestration` repository.

## Rules

- `deploy-orchestration` contains environment state, validation logic, deployment files and server setup only.
- The supported environment reference field is `version`.
- `ref` is deprecated and unsupported.
- Validation must confirm that referenced versions exist as Git tags.
- Secrets are never committed: they live in `.env.secrets` on each server (and later in GitHub Environment secrets).

## Repository structure

```text
environments/
  preprod.yml            # deployed versions, one file per environment
  prod.yml
scripts/
  validate_env.py        # checks format, vX.Y.Z versions and that each tag exists
  render_env.py          # turns an environment file into the .env read by Compose
docker-compose.yml       # full stack built from sibling clones, for local work
docker-compose.prod.yml  # full stack from the GHCR images, for servers
ansible/                 # server preparation playbook and its tests
docs/                    # repository-local documentation
```

There is no promotion script: promotion is a reviewed pull request that
copies versions from `preprod.yml` to `prod.yml` (see [Promotion Flow](./promotion-flow.md)).

## Environment contract

Each environment file declares its format version, the environment name, and
for each service its repository and Git tag:

```yaml
version: 1

environment: prod

services:
  api-back:
    repo: Astrea-EIP/api-back
    version: v0.10.1
```

`validate_env.py` fails when `environment` or `services` is missing, when a
service has no `repo` or `version`, when a version does not match `vX.Y.Z`,
or when the tag does not exist in the repository. The `Validate environments`
workflow runs it on every pull request that changes `environments/*.yml`.

`render_env.py` maps `app-web`, `api-back` and `core-moteur` to
`APP_WEB_VERSION`, `API_BACK_VERSION` and `GRAPHHOPPER_VERSION`. `app-mobile`
is validated but not rendered: it has no server image.

## Deployment today

There is no deploy workflow yet (`deploy-orchestration#34`). A deployment is
done by hand on the server, as described in the `deploy-orchestration` README
("Running from published images") and in [Disaster Recovery](./disaster-recovery.md):
render `.env`, `docker login ghcr.io`, then
`docker compose -f docker-compose.prod.yml --env-file .env up -d`.

## Validation checklist

- `version` is used consistently, with `repo` for every service.
- Referenced tags exist.
- No business logic has been added to the repository.
- No secret is committed.
