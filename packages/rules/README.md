# packages/rules — shared game rules (C6)

Pure functions with no database, no network, no React. Imported by `apps/server` (the authority) and `apps/web` (previews only).

**Moves in from (today duplicated or client-only):**

- Server `utils/`: `abilityBoosts.js`, `choiceRules.js`, `runeLimits.js`, `spellLimits.js`
- Client `client/src/utils/`: `math.js` (dice, `modOf`, proficiency), `stats.js`, `spellSlots.js`, `runes.js`, `levelChoices.js`
- Remove duplicates once both sides import from here: `KEPT_BOOST`, `BOOST_ROWS`, `SUBCLASS_LEVEL`, `runeFits` / `runeFitsItem`

**Dice:** accept an injected random source (`roll(dice, rng)`) so the server rolls for real and tests use a seeded source.

**Every function here gets a unit test** in `tests/unit/`.

## Your notes

- 
