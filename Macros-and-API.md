# Macros & API

Once the world is ready, use `game.rutzForge`.

| Call | |
|---|---|
| `durability(actor, itemId)` | Opens the durability window on that character (and item); both can be left out. |
| `staffMaker(item)` | GM: opens the Staff Maker, empty or on a staff (an item or its uuid). |
| `workbench(actor, mode)` | Opens the workbench. `mode`: `"craft"`, `"smith"` or `"runes"`. |
| `upkeep()` | Opens the upkeep window for the player characters. |
| `projects(actor)` | The character's crafting projects. |
| `start(actor, item, qty)` | Starts a project for an item. |
| `check(actor, projectId)` | Rolls a project's Crafting check. |
| `work(actor, projectId, days)` | Adds days of work to one project. |
| `workAll(actor, days)` | Adds days of work to the character's first active project; returns how many active projects there are. |
| `finish(actor, projectId)` | Pays the rest and finishes it. |
| `abandon(actor, projectId)` | Gives it up. |
| `clockMode()` | What counts work days now: `"plan"`, `"time"` or `"manual"`. |
| `repairsGone()` | `true` when destroyed gear may be Repaired (house rule setting). |

On the module, `game.modules.get("rutz-pf2e-forge").api`:
- `openStaffMaker(item)` — the same Staff Maker opener;
- `openCraft(actor)` — the workbench's crafting tab (Rutz's PF2e Days uses it when Craft is declared).

Hook: `rutzForgeReady` (the API) — when it is ready.

Example — the durability window for the selected token:
```js
const actor = canvas.tokens.controlled[0]?.actor;
game.rutzForge.durability(actor);
```

Example — a day of work for the selected token's character:
```js
const actor = canvas.tokens.controlled[0]?.actor;
if (actor) await game.rutzForge.workAll(actor, 1);
```
