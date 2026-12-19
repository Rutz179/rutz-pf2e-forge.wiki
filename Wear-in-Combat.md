# Wear in combat

With **Wear in combat** on (default), the player characters' gear loses a little HP during fights.

## How it wears
| Setting | Default | |
|---|---|---|
| Wear basis | Combat log (hits taken / damage dealt) | armor wears when its wearer is hit, a weapon when it deals damage · **Once per fight**: each item rolls once at the end |
| Wear timing | Live (during the fight) | wears on each hit and can break mid-fight · **At the end of the fight** |
| Wear chance (%) | 5 | the chance per hit taken or damage dealt |
| Wear amount (dice formula) | 1 | e.g. `1`, `1d4`, `2d4` |
| Hardness reduces wear | Off | on: wear lower than Hardness is blocked |
| Wear notices during combat | Not in chat | In chat every time · In chat only when it breaks |

- Only characters with a player owner wear, and only while a combat is running.
- Live wear shows a number over the token either way.
- Gear that breaks mid-fight gets its [broken effect](Broken-and-Destroyed) at once.

Next: [After the fight](After-the-Fight)
