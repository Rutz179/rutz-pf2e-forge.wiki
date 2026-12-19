# Getting started

## Install
1. Foundry → **Add-on Modules** → **Install Module**.
2. Paste the manifest URL and install:
   ```
   https://github.com/Rutz179/rutz-pf2e-forge/releases/latest/download/module.json
   ```
3. In your world → **Manage Modules** → enable **Rutz's PF2e Forge**.

Requirements: Foundry VTT v13–v14 and the Pathfinder 2e system. The interface follows Foundry's language (English or Korean).

## First steps
1. Open a character sheet. The header has a **Durability** button (for the GM and the character's owner).
2. In the durability window, press **Apply material stats to all gear**: weapons and armor without Hit Points get them from their material.
3. New weapons and armor get theirs by themselves (setting *Material durability for new gear*).

From then on:
- the sheet shows an HP bar by each weapon, armor and shield (click it to open the durability window);
- when gear loses Hit Points, a chat notice says so;
- equipped broken gear gets its effect, and comes back to normal once repaired;
- gear wears down a little in fights ([Wear in combat](Wear-in-Combat)), and the end of an encounter brings the [After the fight](After-the-Fight) card;
- a character sheet's header also has a **Workbench** button: crafting projects, material work and moving runes ([Workbench and crafting](Workbench-and-Crafting)).

Forge has no toolbar button of its own. Its settings window and the Staff Maker are in *Configure Settings*, and behind the **Rutz module settings** button (gears) in the Rutz toolkit group.

## Where to damage gear
Apart from [wear in combat](Wear-in-Combat), Forge doesn't decide when gear takes damage: that is the GM's call (Sunder, a rust monster, acid …). The GM types the damage in the [durability window](Durability#gm-tools); Hardness is taken off first. Or click the item's HP bar there and type its new Hit Points.

Next: [Durability](Durability)
