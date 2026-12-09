---
title: deploy-orchestration
sidebar_position: 5
description: Ownership, accepted changes, and documentation expectations for the deployment orchestration repository.
---

# `deploy-orchestration`

## Purpose

`deploy-orchestration` owns environment state, configuration validation, and promotion workflows for Astrea-EIP.

## Rules

- This repository does not contain business logic.
- Environment mappings and release references belong here.
- The only supported deployment version field is `version`.
- Validation scripts must verify referenced tags through the GitHub API.

## Accepted changes

- `preprod` and `prod` environment files
- validation and rendering scripts
- Docker Compose files for local and server deployment
- the Ansible server setup playbook and its tests
- orchestration documentation

## Forbidden changes

- API, frontend, mobile, or engine feature code
- local business rules unrelated to environment state
- alternative environment reference models such as `ref`

## Local documentation expectations

`deploy-orchestration` should maintain at least:

- `README.md`
- `CONTRIBUTING.md`
- `LICENSE`
- `docs/index.md`
- `docs/environment-format.md`
- `docs/promotion.md`
- `docs/server-setup.md`

## Related workflows

- `Validate environments` on pull requests that change `environments/*.yml`
- controlled preprod to prod promotion through pull requests (no script)
- release version selection from application tags
- deployment by hand for now; the deploy workflow is planned in `deploy-orchestration#34`

See [Deploy Orchestration](../operations/deploy-orchestration.md) for the details.
