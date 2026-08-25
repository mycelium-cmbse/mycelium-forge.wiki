## Build

The `Mycelium.Forge` solution builds with the standard .NET tooling, see [[Development Environment|Development-Environment]] for local build/test commands.

There's no separate "release build" configuration to reason about beyond the usual Debug/Release, what actually gets shipped is a **container image**, built by CI, not a NuGet package built locally.

## Release: the container image

Forge is released as a **Docker image**, published to the GitHub Container Registry at `ghcr.io/mycelium-cmbse/mycelium-forge`. `.github/workflows/container-image.yml` handles this:

| Trigger | What happens |
|---|---|
| Every push / PR | `docker buildx build --sbom=true --provenance=true` runs as a **dry run** (tagged `:ci`, not pushed), proves the image, its SBOM and its provenance all still build. |
| A GitHub **release** is published | The image is built and pushed, tagged with both the release's tag (e.g. `v0.3.0`) and `latest`. The SBOM is then pulled back out of the registry and attached to the release as `mycelium-forge-<tag>.spdx.json`. |

**Cutting a GitHub release is what publishes a deployable image.** There's no separate manual "build and push" step, and no version number to bump in a project file first — the release tag *is* the version.

### To cut a release

1. Make sure `development` is in the state you want released, and rebase/merge it into `main`.
2. On GitHub: **Releases → Draft a new release**, targeting `main`, with a tag for the version  (e.g. `v0.3.0`).
3. Publish the release. `container-image.yml` picks it up automatically — watch the [Actions tab](https://github.com/mycelium-cmbse/mycelium-forge/actions/workflows/container-image.yml) for the build, push and SBOM attachment. 
4. Once it completes, the release page has the SBOM attached and the image is pullable as `ghcr.io/mycelium-cmbse/mycelium-forge:<tag>`.

See [[SBOM]] for what the attached bill of materials contains, and [[Deployment]] for actually running the published image.