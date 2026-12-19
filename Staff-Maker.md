# Staff Maker

A GM window for making magic staves that **PF2e Dailies** can prepare: the spells by rank are written in the staff's description in the form Dailies reads.

## Opening it
- *Configure Settings → Rutz's PF2e Forge → **Open Staff Maker***, or the **Rutz module settings** button in the Rutz toolkit group.
- On a staff's item sheet: the header button **Edit in Staff Maker** (GM).
- Macro: `game.rutzForge.staffMaker()`.

## Making a staff
1. **Name**, the picture (click it), **Level**, **Price** (gp) and **Rarity**.
2. Tick the traditions. *Magical* and *Staff* are always added.
3. **Intro (above the spell list)** — a short description.
4. Drag spells onto the rank rows (**Cantrip**, **1st** … **10th**). Dropped outside a row, a spell goes to its own rank. **Show all ranks** shows the rows up to 10th.
5. **Create**. The staff goes into the **Staves** folder of the Items sidebar. Pick a character in **Also give to** to hand them a copy as well.

## Checks on the list
A spell gets a warning mark when:
- it is not a cantrip but sits in the cantrip row (Dailies needs a rank for it);
- it is a cantrip in a ranked row;
- it sits below its own rank (it can't); higher is fine and shows ↑ (heightened);
- the spell can't be found.

Rituals and non-spells can't go on a staff.

## Editing
- **Edit in Staff Maker** on a staff loads it. **Save** updates it in place; **Create copy** makes a new one.
- If the description was changed outside the maker, the spells are read back from it (the window says so).
- A staff in a locked compendium can't be saved: **Create copy** makes a world copy.
- **New** empties the form.

Next: [Settings](Settings)
