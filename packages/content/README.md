# packages/content — the content pack (C9)

**Moves in from:** `db/content/` (`source/`, `build.ts`, `type.ts`, `SPELLS_README.md`) and `db/seedData/` (`classes.json`, `feature_rules.json`).

**One direction only:** edit `source/*.json` → run `build.ts` → minified pack → server reads it at start.

- Retire `export.ts` once the database catalogs are dropped (C8). Until then, don't edit content in the database.
- Remove `legacy_*.json` after C8.
- `build.ts` writes the pack without indentation (C3).

## Your notes

- 
