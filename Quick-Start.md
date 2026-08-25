## Quick Start

The fastest way to see a working Forge instance, no editor, no local .NET SDK, just Docker.

### Prerequisites

- **Docker Desktop** (or Docker Engine + the Compose plugin on Linux), running.

### Run it

Clone the repository and, from its root:

```bash
git clone https://github.com/mycelium-cmbse/mycelium-forge.git
cd mycelium-forge
docker compose up
```

This builds the app image and brings up everything it currently depends on for local development, PostgreSQL, Garage (object storage), Keycloak (identity provider) and a one-shot database migration, then starts the app itself. Once it settles, browse to **http://localhost:8080**.

Run it a second time and it's a clean no-o, nothing new to migrate, the app starts immediately.

To stop and remove everything, including the data volumes:

```bash
docker compose down -v
```

### What you're actually looking at right now

The app itself is **web-UI-only** at this point, the normal request path doesn't touch Postgres, Garage or Keycloak yet. `docker compose up` starts them anyway because local development is set up ahead of the app consuming them (see [[Development Environment|Development-Environment]]).

### Next steps

- **[[Development Environment|Development-Environment]]**: set up a full IDE-connected dev loop (JetBrains Rider Dev Container, debugging, running tests).
- **[[Developers Experience|Developers-Experience]]**: how to contribute a change.
- **[[Deployment]]**: running Forge somewhere other than your own machine.
