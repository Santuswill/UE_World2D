---
title: "Roguelike: Waves, Pickups, Upgrades & Minimap"
chapter: 13
order: 3
section: "13.3"
permalink: /example-project/roguelike-waves-pickups-upgrades-and-minimap/
---

Open <code class="name">Level_Rogue</code> and <code class="name">Prefab_Rogue</code> under Content/Levels/Roguelike. Follow <code class="name">BP_Rogue_EnemyGenerator</code> for wave progression and <code class="name">BP_Rogue_Pawn_Enemy</code> for enemy behavior. A defeated enemy may drop a heart. The heart collects by overlap and an uncollected heart can remain for a later wave.

At an upgrade choice, compare the current and next value on each card. Inspect <code class="name">WBP_Rogue_AugmentCard</code> for presentation and the player <strong class="ue">Pawn</strong> for the applied value. Open <code class="name">WBP_Rogue_Minimap</code> for the top-right map and wave information. Watch a new enemy appear on the map before it reaches the player.

<p class="illustration" id="fig-13.3-01" lang="zh-CN"><code class="figure-id">FIG-13.3-01</code> （建议配图：截取三张强化卡的选择界面，保留升级前后的数值和右上角小地图。）</p>
