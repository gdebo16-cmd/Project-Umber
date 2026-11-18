# apps/

Runnable programs. Each app imports from `packages/`; apps never import from each other.

- `server/` — the only place game rules run
- `web/` — the site and, later, the phone controller (`/play`)

A third app (`host/`, the 3D realm) may arrive in Part 2.
