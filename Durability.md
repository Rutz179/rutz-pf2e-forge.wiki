# Durability

PF2e gives Hit Points to shields only. Forge gives weapons and armor **Hardness, HP and BT** by their material, as in GM Core.

## By material
Weapons use the "thin" row of the material, armor the full one.

| Gear | Material | Hardness / HP / BT |
|---|---|---|
| Most weapons | Thin iron or steel | 5 / 20 / 10 |
| Clubs, bows, slings, darts, staves | Thin wood | 3 / 12 / 6 |
| Whips | Thin leather | 2 / 8 / 4 |
| Metal armor | Iron or steel | 9 / 36 / 18 |
| Leather armor | Leather | 4 / 16 / 8 |
| Wooden armor | Wood | 5 / 20 / 10 |
| Clothing, unarmored | Cloth | 1 / 4 / 2 |

- **Precious materials** (adamantine, cold iron, silver, dawnsilver, duskwood, dragonhide, dreamweb, grisantian pelt, orichalcum) use GM Core's numbers for their grade.
- Changing an item's material on its sheet updates its Hardness and HP. It keeps the share of HP it had.
- Ammunition and bombs have no durability.

## On the sheet
- An HP bar next to each weapon, armor and shield. The line in the bar is the Broken Threshold.
- Hover: state, HP, BT, Hardness. Broken and destroyed gear also shows a tag.
- Click the bar to open the durability window on that item.
- The bars can show always, only when damaged, or never (setting).

States: **Intact** · **Damaged** · **Broken** (HP at or below BT) · **Destroyed** (0 HP).

## Damage notices
When an item loses Hit Points, a **Gear damaged** card shows the HP before and after, and what a broken or destroyed state means. Who sees it, and the window's other messages: setting *Who sees durability messages*.

## The durability window
Open it with the **Durability** button in a character's or NPC's sheet header, or by clicking a bar.
- The box at the top picks the character. Players see their own characters, and the party's characters they can see (to repair their gear). The GM sees everyone.
- **Everything with HP** — lists other items with Hit Points too.
- **Repairer** — whose Crafting is used for [Repair](Repair), with their rank.
- **Apply material stats to all gear** — gear without HP gets its material's, and precious-material gear is corrected.

Each row: the HP bar (click and type the HP; Enter saves, Esc cancels), the state, BT, Hardness and the **Repair DC**. Buttons:
- **Apply material stats (Hardness …, HP …)** — on an item with no HP yet.
- **Repair** — see [Repair](Repair).
- **Ask to Repair…** — ask a party member (see [Repair](Repair#asking-a-party-member)).

### GM tools
On each row, for the GM:
- **Material…** — set a base material (★ marks the guess for this item). Hardness, HP and BT change to its standard values.
- **DC** box — this item's own Repair DC (empty: by its item level). See [Repair](Repair).
- **Damage** box and the burst button — damage reduced by Hardness.
- Hammer — **Repair fully**.

Next: [Broken and destroyed](Broken-and-Destroyed)
