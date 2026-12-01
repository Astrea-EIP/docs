---
title: Disaster Recovery
sidebar_position: 5
description: How to rebuild a lost preprod or prod server from scratch.
---

# Disaster Recovery

## Purpose

This page explains how to rebuild a server that is lost (deleted, suspended
for good, corrupted) so that the environment runs again with the versions
declared in `deploy-orchestration`.

## What survives and what does not

- **Survives**: everything in Git (`environments/*.yml`, compose files,
  playbook), the published GHCR images, GitHub Environment secrets.
- **Lost with the server**: the hand-written `.env.secrets`, and the data in
  the MongoDB volume unless a backup exists elsewhere.
- A new `Jwt__SigningKey` signs every user out once (see the
  `deploy-orchestration` README, "Token signing key").

## Rules

- A rebuild uses only what is in Git plus `.env.secrets`. Once automated
  deployment exists, the only manual step on the server is writing that file;
  until then, the deployment itself is manual too (step 5).
- Never copy a key or secret into an issue, a chat or a workflow log while
  recovering.
- Preprod is rebuilt and checked before prod when both are lost.

## Procedure

1. Create a new VM: Ubuntu 24.04, x86_64. Note its address. Server access is
   tracked in `deploy-orchestration#32`; the school VM settings were noted in
   the closed `deploy-orchestration#16`.
2. In `deploy-orchestration`, fill in `ansible/inventory.yml` with the new
   address (from `ansible/inventory.example.yml`), then run the server setup:
   `ansible-playbook -i ansible/inventory.yml ansible/server-setup.yml`
   (see `docs/server-setup.md` in that repository). Docker, the `deploy` user,
   the members' SSH keys, the firewall and the deployment directory are now in
   place.
3. As `deploy`, write `.env.secrets` in the deployment directory by hand
   (README, "Token signing key"), `chmod 600`.
4. Once the deploy workflow exists (`deploy-orchestration#34`), update the
   server address in the GitHub Environment secrets it uses, if it changed.
5. Deploy. `deploy.sh <env>` and the deploy workflow are planned in
   `deploy-orchestration#34` and do not exist yet. Until then, deploy by hand
   (not yet tried on a real server):
   - On a team machine, in `deploy-orchestration`, render the versions with
     `python scripts/render_env.py environments/<env>.yml > .env`.
   - Copy `.env` and `docker-compose.prod.yml` to the deployment directory,
     as `deploy`.
   - On the server, as `deploy`, in that directory, run `docker login ghcr.io`
     (the packages are private), then
     `docker compose -f docker-compose.prod.yml --env-file .env up -d`.
6. Check: the checks in the `deploy-orchestration` README ("Running from
   published images") pass, an end-to-end itinerary works, and the environment
   runs the versions in `environments/<env>.yml`.

## Expected duration

Estimated at **30 to 60 minutes** from VM creation to a working environment.
**To be measured** on the first real rebuild; replace this estimate with the
measured time.

## Open points

- `deploy.sh` and the deploy workflow do not exist yet
  (`deploy-orchestration#34`).
- MongoDB backups are not set up (`deploy-orchestration#12`): data is lost with
  the server until they are.
- `docker-compose.prod.yml` publishes MongoDB without authentication, and Docker
  bypasses the server firewall (`deploy-orchestration#36`).
- The self-contained GraphHopper image is not fully validated yet
  (`deploy-orchestration#33`).
- `environments/prod.yml` pins `v0.1.0`, which has no published images: prod
  cannot be deployed until versions validated in preprod are promoted.

## Validation checklist

- The playbook succeeds on the new VM, and a second run changes nothing.
- The deployment succeeds. Once `deploy-orchestration#34` is done, it needs no
  manual step on the server other than `.env.secrets`.
- The measured duration is recorded on this page.
