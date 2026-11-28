---
title: "Palettes, Brushes & Layer Painting"
chapter: 6
order: 3
section: "6.3"
permalink: /tiles-and-terrain/tile-palettes-brushes-and-per-brush-overrides/
---

Edit brush definitions in the palette. Paint their results onto the selected TileLayer in the Prefab Editor.

<h2 id="create-brushes-and-placement-overrides">Create brushes and placement overrides</h2>

Put frequently used tiles beside each other in a <strong class="w2d">Tile Palette</strong>. Make a brush for a single tile or a stamp for a group you often place together. Try the brush on an empty patch before painting over existing work.

For an occasional mirrored or differently sized tree, edit the brush’s flip or display override. For a change that every use should inherit, edit the <strong class="w2d">TileSet</strong> definition instead. Paint the original and the variation side by side to check which level owns the change.

<h2 id="paint-and-erase-cells">Paint and erase cells</h2>

In the <strong class="w2d">Prefab Editor</strong>, select the target <strong class="w2d">TileLayer</strong> in the Outliner and enter <strong class="w2d">Tile Paint</strong>. Choose a palette entry, stamp cells, then use the erase tool to remove individual placements. Check a shared edge at high zoom to verify grid alignment.

Separate ground and decoration when they use different sorting or collision. If a painted floor looks complete but the player falls through, inspect the ground layer and enable <strong class="w2d">Collision Shapes</strong>.

<p class="illustration" id="fig-4.7-01" lang="zh-CN"><code class="figure-id">FIG-4.7-01</code> （建议配图：Prefab 中选中地面 Tile Layer，显示 Palette 当前笔刷、网格和落笔位置。）</p>
