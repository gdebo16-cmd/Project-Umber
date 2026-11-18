# db/migrations — tracked schema changes (C7)

Every schema change becomes one numbered file, applied once per database and recorded in a `schema_migrations` table.

**First migration:** `0001_baseline.sql` = a schema-only dump of the current live database (`pg_dump --schema-only`). Don't hand-write it.

**Replaces:** `db/seeds/add_*.sql`, `db/restructure/01–15`, and `_preamble/apply_local.sql` / `apply_neon.sql`. Keep the old files read-only until the baseline is verified, then archive them.

**Naming:** `0002_short_description.sql`, always increasing, never edited after it has run on Neon.

## Your notes

- Tool choice (see `docs/DECISIONS.md`) →
- 
