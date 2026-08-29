# Database

This section describes how the PostgreSQL schema is shaped, how it gets applied to a real database, and which roles can connect.

> For running Forge against a real deployment, see [[Deployment]]; for the local dev stack, see [[Development Environment|Development-Environment]].

## Schema design

Everything lives in one PostgreSQL schema, `"Forge"`.

### The `Thing` table

The `Thing` class is the abstract super class from which all other types in the Forge model derive. All instances have a row in this so-called `root` table:

```sql
CREATE TABLE "Forge"."Thing" (
    "id" uuid NOT NULL,
    "type" text,
    "data" JSONB,
    PRIMARY KEY ("id")
);
```

- **`type`** column is a discriminator that denotes which concrete class this row represents.
- **`data`** column holds *every scalar attribute of every class*, e.g. `Account.status`, `Thing.createdAt`/`modifiedAt`, everything that isn't a relationship to another instance.

### Per-class tables

Every other class gets its own table alont the inheritance tree, but only for:
- `"id"` (shared primary key with `Thing`)
- Relationship-typed properties (references to other classes), never for scalar attributes

For example:

```sql
CREATE TABLE "Forge"."Account" (
    "id" uuid NOT NULL,
    "forge" uuid NOT NULL,
    "owner" uuid NOT NULL,
    PRIMARY KEY ("id")
);
```

### Generalization (inheritance)

A class hierarchy like `Account → Scope → Namespace → Thing` becomes **one table per level**, all sharing the same `id` value, each independently foreign-keyed straight to `Thing.id`:

```sql
ALTER TABLE "Forge"."Account" ADD CONSTRAINT "Account_Thing_FK_Source"
    FOREIGN KEY ("id") REFERENCES "Forge"."Thing" ("id") ON DELETE CASCADE ON UPDATE CASCADE DEFERRABLE;
```

Every subtype and base-class table has this same kind of FK to `Thing`, not to each other. Deleting the `Thing` row cascades to every table sharing that `id`, at every level, in one shot.

### Composition vs. reference

- A **composite** (owning) UML relationship becomes a foreign key with `ON DELETE CASCADE` — deleting the owner deletes what it owns.
- A plain **reference** becomes a foreign key with no cascade (`NO ACTION`, the default) — you can't delete something that's still referenced elsewhere.

### Many-to-many

A many-to-many association becomes a junction table named `{Source}_{property}__{Target}`, e.g. `"Organization_administrator__Account"`, with a composite primary key and a cascading FK + index on each side.

### Autovacuum

Every table gets fixed-threshold autovacuum settings rather than PostgreSQL's default percentage-based ones:

```sql
ALTER TABLE "Forge"."Thing" SET (autovacuum_vacuum_scale_factor = 0.0);
ALTER TABLE "Forge"."Thing" SET (autovacuum_vacuum_threshold = 2500);
```

This keeps vacuum/analyze frequent regardless of table size, rather than the default scaling with row count (which would vacuum a large, busy table less and less often relative to its write rate).

## How migrations work

Migrations are applied by [DbUp](https://dbup.readthedocs.io/), not an ORM migration tool, see `Mycelium.Forge/Orm/Migrator.cs`. Numbered SQL scripts under `Mycelium.Forge/Orm/Migrations/` are embedded in the assembly and applied **in one transaction**, in filename order, tracked in a `schemaversions` table DbUp creates automatically.

- **`Script0000_AdvisoryLock.sql`** takes a transaction-scoped Postgres advisory lock (`pg_advisory_xact_lock`) so two concurrent migrator invocations serialize instead of racing. A losing invocation blocks until the first commits, then finds a stale script list, hits a real SQL error re-applying already-applied DDL, and its whole transaction rolls back cleanly. It's safe to just retry, it applies nothing the second time.
- **`Script0001_InitialSchema.sql`** *is* the generator's output, same "AUTOMATICALLY GENERATED, ANY MANUAL CHANGES WILL BE OVERWRITTEN" banner as `schema.sql`. It's the baseline, frozen as migration #1. Every schema change *after* this point is meant to be a hand-written delta in a new numbered script (`Script0002...`), never an edit to `Script0001` itself. A generator can emit the schema's current *state*, but not a safe *delta* from one state to the next (a diff can't tell a rename from a drop-and-add).
- **A CI check that the migrations and the generated schema still agree** (build one database by replaying every migration, another from a fresh `schema.sql`, and fail if they differ) is planned but **not implemented yet**. Nothing currently stops the two from silently drifting apart.

**Running it:** `dotnet Mycelium.Forge.dll migrate`: an explicit, one-shot command, never something every replica runs at its own startup. It reads a connection string from `DatabaseConnection` config (env vars in Docker) or `ConnectionStrings:Default`.

- **Dev** (`docker-compose.yml`): the `migrator` service runs this once, and `app`/`workspace` wait for it to complete successfully before starting.
- **Prod** (`docker-compose.prod.yml`): same shape — before this was added, production had no database wiring at all.

## Accounts used to access the database

Two Postgres roles exist, both created when the `postgres` container first initializes (via `docker/postgres/00-create-roles.sh`, a `docker-entrypoint-initdb.d` script):

| Role | Used by | Privileges |
|---|---|---|
| `forge` | The one-shot `migrator` | Full: it's the role the Postgres image bootstraps from `POSTGRES_USER`, owns the `Forge` schema and everything in it (it's the role that ran the DDL) |
| `forge_runtime` | Nothing yet | Can log in, but **has no grants on anything**, no `GRANT` has been issued to it yet |

**Passwords, and why they're not in the repo:**
- **Dev**: fixed, checked-in, throwaway values directly in `docker-compose.yml` (that file says so at the top: every credential in it is dev-only and never used elsewhere).
- **Prod**: generated by the operator (`openssl rand -base64 32`) into `.env.prod`, which is gitignored (`.gitignore` excludes `.env.*`, with an explicit exception for `.env.*.example` templates). See [[Deployment]] for the full setup.
