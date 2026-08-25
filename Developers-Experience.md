We welcome contributions to the Mycelium Forge codebase. Please read the [Contributing Guidelines](https://github.com/mycelium-cmbse/mycelium-forge/blob/development/.github/CONTRIBUTING.md), they cover how to make a pull request and the code style guidelines in full. This page is the short version, plus what actually runs in CI.

## Tickets, branches and pull requests

- **GitHub Issues** track work, and new issues are added automatically to the [project board](https://github.com/orgs/mycelium-cmbse/projects/6).
- Branch off `development`, not `main`, despite `main` being the repository's declared default branch, every PR targets `development`.
- Send a descriptive pull request; **a PR with tests is a PR that's likely to get pulled in.**
- PRs are reviewed on GitHub and gated by the SonarQube quality check below before merge.

See [[Development Environment|Development-Environment]] for the code style rules themselves (4-space indents, no underscore-prefixed members, `Verify_that_…` test naming, and the rest).

## Continuous Integration

[GitHub Actions](https://github.com/mycelium-cmbse/mycelium-forge/actions) run on every push and pull request:

- **Build & Test & SonarQube** (`CodeQuality.yml`) — restores, builds, runs the test suite with coverage, and pushes the results to [SonarCloud](https://sonarcloud.io/summary/new_code?id=mycelium-cmbse_mycelium-forge) for its quality gate. End-to-end tests are excluded until they're self-hosting.
- **CodeQL** — semantic code analysis for security vulnerabilities, plus a weekly scheduled scan.
- **NuGet package reference check** — flags outdated, deprecated or vulnerable package references (daily schedule too), opening/updating a tracking issue automatically when it finds something.
- **Container image** (`container-image.yml`) — proves the Docker image still builds on every push; see [[Build and Release|Build-And-Release]] for what happens on an actual release.

## IDE

The core development team uses **JetBrains Rider**, with a Dev Container so contributors (and agent tooling) share one environment, see [[Development Environment|Development-Environment]]. The solution's `.DotSettings` file carries the team's preferred ReSharper code styles.

## Build status

[![Build & Test & SonarQube](https://github.com/mycelium-cmbse/mycelium-forge/actions/workflows/CodeQuality.yml/badge.svg?branch=development)](https://github.com/mycelium-cmbse/mycelium-forge/actions/workflows/CodeQuality.yml)

## Code Quality

[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=mycelium-cmbse_mycelium-forge&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=mycelium-cmbse_mycelium-forge)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=mycelium-cmbse_mycelium-forge&metric=coverage)](https://sonarcloud.io/summary/new_code?id=mycelium-cmbse_mycelium-forge)
[![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=mycelium-cmbse_mycelium-forge&metric=security_rating)](https://sonarcloud.io/summary/new_code?id=mycelium-cmbse_mycelium-forge)
