# Workbench and crafting

The **Workbench** button in a character's sheet header opens the workbench. It has up to three tabs: **Crafting projects**, [Material work](Material-Work) and [Move runes](Moving-Runes). Crafting is a visible project (Craft, Player Core): setup, the check, then days of work.

## Starting a project
1. Pick the character at the top (their Crafting rank and funds show next to it, with the **My coins / Party stash** switch when the character belongs to a party with a stash).
2. Pick a formula on the left (**Find a formula** searches the formula book), or drop an item onto the window.
3. The right side shows **Price**, **Materials (half Price)**, progress **Per day** (more on a critical), **Free in** (days until it costs nothing more), and the DC. Problems are listed: not trained, the item's level above the character's, an uncommon item without its formula.
4. Set **Quantity** and press **Start crafting (N day(s) of setup)**, or **Crafting check (DC …)** when there is no setup.

## The stages
- **Setup** — 1 day with the formula, 2 without (*Crafting setup days*; −1 = by the rules). The materials must be at hand; nothing is paid yet.
- **Check** — the Crafting check against the item's level DC. Success: the materials (half the Price) are paid and work begins. Failure: nothing is lost, try again. Critical failure: some materials are lost.
- **Work** — each day takes the day's progress (the Earn Income table for the character's level and rank, × *Crafting daily progress rate*) off what is left. **Finish now** pays the rest at any time; when the progress covers it all, the item is done at no extra cost.

The project shows on the character as an effect **Crafting: …**. **Abandon** (×) gives it up; paid materials aren't refunded.

## Days of work
*Crafting work days* decides what counts a day:
| Choice | |
|---|---|
| **Auto** (default) | the day planner with Rutz's PF2e Days on, otherwise the world clock |
| **Craft hours in the day planner** | 8 Craft hours in Days' planner make one work day |
| **When the world clock advances** | each day that passes |
| **Manually** | the **+1 day** button (and **+N days** with *Days per step*) |

## The workbench rent
The strip at the top shows which jobs need a paid workbench (a rented smithy or workshop) and its rent.
- *Workbench rent (per project)*: the fee in gp; 0 = no paid bench.
- *Rent calculation*: **Per project**, **By level** (value × level gp), or **By Earn Income** (a day's income at that level × value).
- *Needs a paid bench: …* — Repair (off), crafting projects (off), reforging in a material (on), taking a material out (on), moving runes (on). A job that needs a bench can't be done while the rent is 0.
- **Own workbench** — a workshop from a spell, or one's own forge: while it is on, no bench fee. The character's owner or the GM switches it.

## Paying
Materials, rent and the rest are paid from the character's coins, or from the party stash with **Party stash** picked (setting *Pay from the party stash*, on by default). A player paying from a stash they don't own needs a GM online.

Next: [Material work](Material-Work)
