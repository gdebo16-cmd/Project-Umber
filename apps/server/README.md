# apps/server — Express + Socket.IO

**Moves in from:** `index.js`, `db.js`, `routes/`, `controllers/`, `models/`, `utils/`, `Services/` (Path step 1).

| Folder | Holds | Comes from |
|--------|-------|-----------|
| `src/routes/` | One router per resource: `auth`, `characters`, `creator`, `campaigns`, `content`, `monsters` (later `scenes`, `table`, `spells`) | `routes/api.js` (81 routes, split in C13) |
| `src/services/` | Rules applied to data: create, level-up, inventory, spells, runes, rolls | Logic now in `controllers/` and `models/` |
| `src/db/` | The `pg` pool and SQL queries only | `db.js` + the query parts of `models/` |
| `src/realtime/` | Socket.IO rooms, presence, roll broadcast, table sync | The `io.on(...)` block in `index.js` |

**Rule:** routes stay thin (parse → call a service → respond). Services own decisions. `src/db/` never decides anything.

**Delete instead of moving:** `models/database.js`, `models/user.js`, `Services/userService.js` (C1), and `models/idMap.js` (after C8).

## Your notes

- 
