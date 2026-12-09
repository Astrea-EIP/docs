---
title: Branch Naming
sidebar_position: 3
description: Mandatory branch naming patterns for Astrea-EIP work branches.
---

# Branch Naming

## Purpose

This page defines the mandatory naming convention for work branches.

## Rules

- Every branch name must start with a work type.
- Every branch name must include the issue identifier.
- The description must be short, lowercase, and hyphen-separated.

## Required patterns

- `feat/<issue-id>-<scope>-<desc>` (the long form `feature/` is also accepted)
- `fix/<issue-id>-<scope>-<desc>`
- `chore/<issue-id>-<scope>-<desc>`
- `docs/<issue-id>-<scope>-<desc>`
- `ci/<issue-id>-<scope>-<desc>`

The prefix matches the main commit type of the branch (see [Commit Messages](./commits.md)). Branches opened by Dependabot (`dependabot/...`) are exempt.

## Examples

Valid names:

- `feat/123-auth-login`
- `fix/248-api-timeout`
- `chore/301-deps-pnpm-cache`
- `docs/25-ops-disaster-recovery`
- `ci/88-web-publish-image`

Invalid names:

- `login-feature`
- `feature/auth-login`
- `bugfix-123`
- `feat/123`
- `bugfix/123-login`

## Validation checklist

- The branch starts with `feat` (or `feature`), `fix`, `chore`, `docs`, or `ci`.
- The issue identifier is present.
- The scope and description are readable and hyphenated.
