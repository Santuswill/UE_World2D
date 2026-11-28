---
title: "Building a Player-Centered Minimap"
chapter: 4
order: 10
section: "4.10"
permalink: /cameras-and-map-views/building-a-player-centered-minimap/
---

Place a rectangular <strong class="w2d">Map View</strong> in the top-right corner of the HUD. Set its follow target to the player and choose an Ortho Width a little larger than the gameplay camera’s. Give the player a directional pointer and each enemy a fixed red dot.

Walk away from a stationary enemy. The player stays centered while the dot moves toward an edge of the map. Spawn and remove an enemy and confirm its marker appears and disappears with it. See <a href="{{ '/example-project/roguelike-waves-pickups-upgrades-and-minimap/' | relative_url }}">13.3 · Roguelike: Waves, Pickups, Upgrades &amp; Minimap</a> for the sample widget and its wave status.

<p class="illustration" id="fig-11.9-01" lang="zh-CN"><code class="figure-id">FIG-11.9-01</code> （建议配图：Roguelike 实际视口和右上角小地图同时入镜，标出玩家指针以及主视口外的敌人点。）</p>
