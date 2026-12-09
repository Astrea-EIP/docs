---
title: core-moteur
sidebar_position: 4
description: Ownership, accepted changes, and documentation expectations for the engine and business logic repository.
---

# `core-moteur`

## Purpose

`core-moteur` owns the engine and core business computation logic of Astrea-EIP.

## Rules

- Domain computation and business logic belong here.
- UI code and deployment orchestration must not be implemented here.
- Engine changes must be tested and documented because they can affect multiple consumers.

## Accepted changes

- Calculation and decision logic
- domain services and shared computation rules
- engine tests and validation datasets
- engine architecture and setup documentation

## Forbidden changes

- frontend screens
- deployment state files
- handbook governance rules

## Local documentation expectations

`core-moteur` should maintain at least:

- `README.md`
- `CONTRIBUTING.md`
- `LICENSE`
- `docs/index.md`
- `docs/setup.md`
- `docs/architecture.md`

## Stack

The `AstreaEngine` C# library (`lib/`, .NET 8) and the GraphHopper routing
engine (`graphhopper/`: Dockerfile, configuration, custom models). Both share
the repository's tags: a `core-moteur` tag pins the library consumed by
`api-back` (`engine-version.txt`) and the `graphhopper` image deployed by
`deploy-orchestration`.

## Related workflows

- CI: library build, GraphHopper started on the Nantes test map, `dotnet test`
- `Auto Tag` on merged `main`, then `Publish Image`, which downloads the Pays-de-la-Loire OSM extract, builds the routing graph, smoke-tests it and pushes `ghcr.io/astrea-eip/graphhopper:<tag>`
- `Build and Release` on every tag, attaching `AstreaEngine.dll` to a GitHub Release
- `Build GraphHopper image` when `graphhopper/` changes on `main`, as a build check only
- local documentation in `docs/` (`setup.md`, `architecture.md`, `routing-api.md`)
