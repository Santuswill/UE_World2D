---
title: "Map Views, Presets & Markers"
chapter: 4
order: 5
section: "4.5"
permalink: /cameras-and-map-views/adding-a-map-view-to-a-widget/
---

Add a map to a HUD in UMG, then choose how each object appears at map scale.

<h2 id="add-a-map-view">Add a Map View</h2>

Open a <strong class="ue">User Widget</strong> in the UMG Designer and add a World2D <strong class="w2d">Map View</strong> to its layout. Give it an explicit rectangular area and a plane. Set a center and Ortho Width before enabling follow. Put the widget on screen and start with one easy-to-recognize marker.

A larger map width shows more world space in the same rectangle. If the map is empty, check the view preset, plane and center, then test with markers enabled. An empty panel can simply be looking somewhere else.

<p class="illustration" id="fig-11.6-01" lang="zh-CN"><code class="figure-id">FIG-11.6-01</code> （建议配图：在 UMG Designer 中选中 Map View，保留其矩形布局、Plane 和 Ortho Width。）</p>

<h2 id="choose-a-map-representation">Choose a map representation</h2>

Define view presets in <strong class="ue">Project Settings</strong> → <strong class="ue">Plugins</strong> → <strong class="w2d">World2D</strong> → <strong class="w2d">Map View</strong>. On the Map View, choose the preset. On the object, enable <strong class="w2d">Use Map Representations</strong> and add a rule for that preset.

| Representation | Use it for | Configuration |
| --- | --- | --- |
| None | Hide an object from this map | Add a matching rule and choose None. |
| Source | Show the object’s original visual | Choose Source to draw the artwork at map scale. |
| Icon | Display a legible symbol | Assign <strong class="w2d">Icon</strong> and set its size in pixels. |
| Widget | Show a custom UMG marker | Assign <strong class="w2d">Widget Class</strong> and set its layout size. |
| Color | Simplify a large floor or backdrop | Set <strong class="w2d">Color</strong>. The rectangle follows the source size, pivot and layer. |

If the object disappears after enabling overrides, check the preset names and the fallback rule. An entry with an empty preset list can serve as the fallback.

<h2 id="attach-a-map-marker">Attach a map marker</h2>

Add a World2D Map Marker component when an <strong class="ue">Actor</strong> needs a point symbol at its location. Set its default visual to an icon or widget, choose its size and set the tint. Use Fixed rotation for a label or Follow Direction for an arrow that should turn with the component.

Keep marker size legible as the map zooms out. If the same Actor appears twice, check whether its source representation and a separate marker both draw. Keep both only when they communicate distinct things, such as a building footprint and an entrance symbol.

<h2 id="center-the-minimap-on-the-player">Center the minimap on the player</h2>

Place a rectangular <strong class="w2d">Map View</strong> in the top-right corner of the HUD. Set its follow target to the player and choose an Ortho Width a little larger than the gameplay camera’s. Give the player a directional pointer and each enemy a fixed red dot.

Walk away from a stationary enemy. The player stays centered while the dot moves toward an edge of the map. Spawn and remove an enemy and confirm its marker appears and disappears with it. See <a href="{{ '/example-project/roguelike-waves-pickups-upgrades-and-minimap/' | relative_url }}#inspect-waves-upgrades-and-minimap">13.3 · Inspect waves, upgrades and minimap</a> for the sample widget and its wave status.

<p class="illustration" id="fig-11.9-01" lang="zh-CN"><code class="figure-id">FIG-11.9-01</code> （建议配图：Roguelike 实际视口和右上角小地图同时入镜，标出玩家指针以及主视口外的敌人点。）</p>
