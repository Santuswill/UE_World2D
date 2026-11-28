---
title: "Roguelike"
chapter: 13
order: 3
section: "13.3"
permalink: /example-project/roguelike-waves-pickups-upgrades-and-minimap/
---

Use the roguelike to follow a spawn wave through enemy behavior, overlap pickups, upgrade selection and minimap updates.

<h2 id="inspect-waves-upgrades-and-minimap">Inspect waves, upgrades and minimap</h2>

Open `Content/Levels/Roguelike/Level_Rogue`. The level layout is in `Prefab_Rogue`.

| To inspect | Open | Check in Play |
| --- | --- | --- |
| Wave progression and enemy behavior | `BP_Rogue_EnemyGenerator`, `BP_Rogue_Pawn_Enemy` | Watch a new wave spawn and an enemy drop a heart. An uncollected heart can remain for a later wave. |
| Upgrade cards | `WBP_Rogue_AugmentCard` and the player Pawn | Compare the current and next values on a card, then inspect the value applied by the Pawn. |
| Minimap and wave information | `WBP_Rogue_Minimap` | Watch an enemy appear on the top-right map before it reaches the player. |

<div id="fig-13.3-01"></div>
