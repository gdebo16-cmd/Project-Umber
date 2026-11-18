# apps/web — React + Vite

**Moves in from:** `client/` (Path step 1), then regroups by feature (Path step 6).

| Folder | Holds | Comes from |
|--------|-------|-----------|
| `src/features/characters/` | Sheet, edit, inventory | `client/src/sheet/`, `pages/EditCharacterPage.jsx`, `pages/InventoryPage.jsx` |
| `src/features/creator/` | The 4-step creator | `pages/CreateStep1–4.jsx`, `CreateDescription.jsx`, `StepNav.jsx`, `LevelChoices.jsx` |
| `src/features/campaigns/` | List, create, join, campaign page | `pages/Campaign*.jsx`, `CreateCampaign.jsx`, `JoinCampaign.jsx` |
| `src/features/monsters/` | Monster sheet through the shared sheet + a `monster` adapter | `client/src/monster_sheet/` (copy of `sheet/`, merged in C5) |
| `src/features/spells/` | Spell book, later the spell creator | `sheet/actions/SpellsTab.jsx`, `SpellBook.jsx` |
| `src/features/table/` | 2D hex table (Phase 2) | new |
| `src/features/play/` | Phone controller (Phase 6) | new |
| `src/ui/` | Shared components, themes, hooks | `components/`, `styles/`, `hooks/` |

**Rule:** game math comes from `packages/rules`, never from local copies. The browser previews numbers; the server rolls.

## Your notes

- 
