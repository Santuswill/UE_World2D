---
title: "Roguelike"
chapter: 13
order: 2
section: "13.2"
permalink: /example-project/roguelike-waves-pickups-upgrades-and-minimap/
---

Use the roguelike to follow a spawn wave through enemy behavior, overlap pickups, upgrade selection and minimap updates.

<figure class="guide-figure guide-figure--screenshot" id="fig-13.3-01">
  <a href="{{ '/assets/images/example-project/rift-arena.png' | relative_url }}" style="width: 100%;"><img src="{{ '/assets/images/example-project/rift-arena.png' | relative_url }}" width="1920" height="1080" style="width: 100%; height: auto;" alt="The first wave in Rift Arena with the player, enemies and the minimap."></a>
</figure>

<h2 id="inspect-waves-upgrades-and-minimap">Inspect waves, upgrades and minimap</h2>

First, [install World2D in the example project]({{ '/example-project/' | relative_url }}#set-up-the-example-project). Open `World2DDemo.uproject` from the [separate example project](https://drive.google.com/file/d/1gmHnyA4FoHrw0Kp7Idx5vbLlEB-LaM0h/view?usp=sharing). In its Content Browser, `/Game/` refers to the project’s **Content** folder. Open the map at `/Game/Levels/Roguelike/Level_Rogue`. The level layout is in `Prefab_Rogue`.

| To inspect | Open | Check in Play |
| --- | --- | --- |
| Wave progression and enemy behavior | `BP_Rogue_EnemyGenerator`, `BP_Rogue_Pawn_Enemy` | Watch a new wave spawn and an enemy drop a heart. An uncollected heart can remain for a later wave. |
| Upgrade cards | `WBP_Rogue_AugmentCard` and the player Pawn | Compare the current and next values on a card, then inspect the value applied by the Pawn. |
| Minimap and wave information | `WBP_Rogue_Minimap` | Watch an enemy appear on the top-right map before it reaches the player. |
