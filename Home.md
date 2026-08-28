# Mycelium Forge

**Mycelium Forge** is the artefact registry of the Mycelium ecosystem, a package registry for MBSE artefacts, It covers SysML v2, KerML, ECSS-E-TM-10-25 and Capella formats.

Forge exposes three surfaces over one backing store, all served by a single deployable
(`Mycelium.Forge`):

| Surface | Consumers |
|---|---|
| Public web interface | Humans, search engine crawlers |
| Forge HTTP API | Mycelium Bloom, CI/CD, third-party tools |
| First-party client libraries | Bloom, CI/CD, third-party tools, editors |

Forge is deployable standalone, it ships its own identity provider (Keycloak) and doesn't require the rest of the Mycelium platform (Fabric, Bloom) to run.

## Where to start

- **[[Quick Start]]**: see a working instance running in minutes.
- **[[Development Environment|Development-Environment]]**: set up a full local dev environment.
- **[[Developers Experience|Developers-Experience]]**: how contributions, CI and code review work.
- **[[Build and Release|Build-And-Release]]**: how the container image gets built and published.
- **[[Deployment]]**: running Forge on your own server.
- **[[Database]]**: the PostgreSQL schema, how migrations are applied, and which roles can connect.
- **[[SBOM]]**: the Software Bill of Materials shipped with every image.

For the full architecture and the reasoning behind it, see [`docs/design.md`](https://github.com/mycelium-cmbse/mycelium-forge/blob/development/docs/design.md) in the repository; this wiki gives the practical, day-to-day view; that document is the record of
*why* things are the way they are.

## Project

- **Repository**: [mycelium-cmbse/mycelium-forge](https://github.com/mycelium-cmbse/mycelium-forge)
- **License**: Apache-2.0
- **Issues**: [GitHub Issues](https://github.com/mycelium-cmbse/mycelium-forge/issues)
- **Contributing**: [CONTRIBUTING.md](https://github.com/mycelium-cmbse/mycelium-forge/blob/development/.github/CONTRIBUTING.md)

## Build status

[![Build & Test & SonarQube](https://github.com/mycelium-cmbse/mycelium-forge/actions/workflows/CodeQuality.yml/badge.svg?branch=development)](https://github.com/mycelium-cmbse/mycelium-forge/actions/workflows/CodeQuality.yml)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=mycelium-cmbse_mycelium-forge&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=mycelium-cmbse_mycelium-forge)
