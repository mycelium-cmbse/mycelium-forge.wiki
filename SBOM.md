# Software Bill of Materials (SBOM)

Every Forge container image ships with an attached Software Bill of Materials and provenance attestation, satisfying `SSS-CC-SUP-SBM`. This is built into the image build itself, not a separate step someone can forget to run.

**Why an SBOM:**

- **Transparency**: a detailed inventory of everything that went into the image: base images, installed packages, and their versions.
- **Security assurance**: lets anyone running Forge track vulnerabilities in what they've actually deployed, not just what's in the source repo.
- **Compliance**: auditable licensing and dependency provenance, which matters for the on-premise and air-gapped deployments Forge targets.

## How it's produced

`.github/workflows/container-image.yml` builds the image with:

```
docker buildx build --sbom=true --provenance=true
```

- `--sbom=true` has BuildKit scan the final image stage and emit an SPDX document.
- `--provenance=true` records how and where the image was built (build platform, source commit).

Both are stored as **separate OCI manifests that reference the image**,  they travel with a normal `docker pull`/registry usage, but are **lost by `docker save`**.

## Where to find it

- **Pulling from GHCR**: the SBOM and provenance attestations come along with the image automatically. Inspect them with:
  ```bash
  docker buildx imagetools inspect ghcr.io/mycelium-cmbse/mycelium-forge:<tag> --format '{{ json .SBOM.SPDX }}'
  ```
- **GitHub Releases**: because air-gapped sites take delivery as a tarball (`docker save`, which drops attestations), the SPDX document is additionally pulled out and attached to the GitHub release itself as `mycelium-forge-<tag>.spdx.json`, a consumer without registry access can still get the SBOM as a plain file.

See [[Build and Release|Build-And-Release]] for when this actually runs (every push builds and verifies the image, but only a GitHub release pushes it and attaches the SBOM).
