# Changelog

Notable changes to Homeio are recorded in this file.

Record new changes under `Unreleased`, grouped as `Added`, `Changed`, `Deprecated`,
`Removed`, `Fixed`, or `Security` as appropriate. When publishing a release, move
its entries into a versioned section with the release date (`YYYY-MM-DD`).

## [Unreleased]

## [1.0.0] - 2026-12-08

### Removed

- `db-export`, `db-import`, `db-export-local`, and `db-import-local` Makefile
  targets; database transfers remain available through `scripts/database_transfer.py`.

### Changed

- Describe every public Makefile command in Spanish with an icon in `make help`,
  including parameters and shared-database restore precautions. Each command is
  written explicitly in the help recipe, without AWK or comment parsing.

- Share `data/homeio.sqlite3` between local commands and Docker using a bind mount
  and the host user/group IDs, preserving private SQLite file permissions.
  Environment setup creates the host directory before Docker starts.

- Renamed Spendio to Homeio across the Python package, UI, environment variables,
  session cookie, scripts, Makefile, Docker configuration, and documentation.
  Existing installations must update environment keys and migrate Docker data
  as described in the README; SQLite schemas remain unchanged.

- Moved all Docker configuration and the entrypoint to the repository root;
  replaced the `.dockerignore` symlink with a regular file and updated Compose
  paths, Makefile commands, transfer scripts, documentation, and agent guidelines.
  The local project identity and shared data directory remain unchanged.

- Place the archive movement button beside Cancel on the edit form.

- Bind-mount `/srv/homeio` from the Coolify server at `/data` for persistent
  database and backup storage; document permissions and migration from the old volume.

- Honor `HOMEIO_DATABASE` in both Compose deployments and add `HOMEIO_BACKUP`
  for persistent backup storage, including safety copies before restoration.
  Backups without an explicit destination receive unique filenames. Documented
  persistent volume paths and migration requirements.

### Fixed

- Align movement date, category and site filter labels and controls despite date help text.

- Renamed the Coolify definition to `compose-coolify.yaml` and resolved
  its build context from the repository root; updated deployment settings.

### Added

- Optional inclusive start/end dates, category and site filters on movements,
  preserving description search and filters across pagination and movement types.
  The movements page defaults to the current month, with all categories and sites.
  Clearing the date filters allows browsing all dates.

- `make export-sql` and CLI command to export a consistent full SQLite SQL dump
  to `HOMEIO_BACKUP` or an explicit destination, without overwriting existing files.

- Configurable `HOMEIO_VERSION` label next to the header logo, available locally
  and in Coolify, defaulting to the release version (`1.0.0`).

- Quick expense/income filters on the movements page, defaulting to expenses
  and preserving the selection in search and pagination.

- Dedicated Coolify Compose configuration with persistent SQLite storage,
  required deployment variables, HTTPS settings, and a Python health check.
  Documented deployment, data migration, and daily backup scheduling.

- Makefile commands to export and restore complete SQLite snapshots through
  `import/`, for Docker and local databases, with validation, automatic safety
  backups, session revocation, and Docker service stop/start during restoration.
- Executable `scripts/import_sql.sh` to load the current SQL backup into Docker
  or local SQLite, with a dry run and an optional source path.
- Initial project README, license, and Git ignore rules.
- Python agent guidelines for Domain-Driven Design, hexagonal architecture,
  security, testing, and English code comments and docstrings.
- Project changelog.
- Household accounting application with a custom WSGI framework, Jinja HTML
  templates, light Bootstrap layouts, and JavaScript charts using Chart.js.
- Monthly summaries, searchable paginated movements, movement creation/editing/
  archiving, and editable category and establishment catalogs.
- SQLite persistence with integer-cent amounts and domain/application/adapter
  boundaries.
- Validated MariaDB dump import preserving identifiers, relationships, dates, and
  activity flags, with dry runs, atomic writes, and duplicate-import protection.
- Console user management, session-revoking password resets, and SQLite backups.
- Environment configuration, Makefile workflows, pinned runtime dependencies,
  requirement compilation, Docker Compose, and a persistent database volume.
- Automated domain, importer, persistence, authentication, and HTTP tests.

### Security

- Salted scrypt password hashes, opaque server-side sessions, CSRF protection,
  persistent login throttling, host validation, HTML escaping, and security headers.
- No public registration or SQL uploads; administrative operations require console
  access. All provisioned users share one household ledger.
- Private configuration and household data excluded from Git and Docker builds.
