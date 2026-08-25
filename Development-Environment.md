## Development Environment

**Forge** is developed using **JetBrains Rider**, with a Dev Container so the whole team (and agent tooling) shares one environment. The solution includes a `.DotSettings` file with the team's preferred ReSharper code styles and formats.

The full step-by-step setup — Dev Container in Rider, or running the supporting services standalone if you'd rather work outside a container — is documented in [`docs/getting-started.md`](https://github.com/mycelium-cmbse/mycelium-forge/blob/development/docs/getting-started.md) in the repository. This page covers the parts worth knowing at a glance; that document is the one to
actually follow.

### SDK and solution

- Targets **.NET 10.0**, `LangVersion` 14.
- Classic, flat `.sln` layout (`Mycelium.Forge.sln`) — one solution, no nested solution folders.
- `Mycelium.Forge` is the only deployable: it hosts both the public web interface and the Forge HTTP   API in one process. `Mycelium.Forge.Client` is a separate, standalone client library.

### The Tailwind build

`Mycelium.Forge` opts into a Tailwind CSS build via `Directory.Build.targets`, which fetches and checksum-verifies the standalone Tailwind CLI during `dotnet build` — there's no Node.js or `pnpm` step to install separately. If `wwwroot/css/app.css` looks unstyled or missing, this step is why — check that the build actually ran, not that Node is installed.

### Build and test commands

```bash
# Restore
dotnet restore Mycelium.Forge.sln

# Build
dotnet build Mycelium.Forge.sln

# Run all tests
dotnet test Mycelium.Forge.sln

# Run a single test by name
dotnet test Mycelium.Forge.Tests --filter "FullyQualifiedName~Verify_that_the_liveness_probe_reports_healthy"
```

CI additionally excludes end-to-end tests from the default run (`--filter TestCategory!=EndToEnd`), those drive a host over the network and aren't self-hosting yet.

### Testing

- **NUnit** is the test framework, with bUnit for Blazor component tests and `Microsoft.AspNetCore.Mvc.Testing`/`WebApplicationFactory` for integration-style tests.
- **Test fixture naming**: `{ClassName}TestFixture`.
- **Test method naming**: `Verify_that_{scenario_in_snake_case}`.
- Coverage excludes the code generator's own test projects and generated `AutoGen*` output, that code is machine-generated and not hand-maintained, so coverage numbers reflect hand-written code.

### Code conventions

From [CONTRIBUTING.md](https://github.com/mycelium-cmbse/mycelium-forge/blob/development/.github/CONTRIBUTING.md):

- Indent with 4 spaces, not tabs.
- No underscore (`_`) prefix for member names; use `this.` to access instance members.
- Use `var` unless the inferred type isn't obvious.
- Use C# type aliases (`int`, `string`, …) over BCL names (`Int32`, `String`, …).
- Meaningful, descriptive names, no Hungarian notation.
- Always brace `if`/`else`/`using` blocks, even single-line ones.
- `using` statements go inside the namespace.
- No regions, ever.

Every `.cs` file also starts with the Apache-2.0 copyright header block, copy it from any existing file rather than retyping it.

If you use ReSharper, the repository's `.DotSettings` file covers most of the above automatically.
