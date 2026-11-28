---
title: "Grid Placement & Tile Appearance"
chapter: 6
order: 2
section: "6.2"
permalink: /tiles-and-terrain/tile-placement-grid-anchor-and-placement-offset/
---

The Prefab grid locates a cell. Placement fields align a tile to that cell, and display fields position the artwork inside the placement.

<h2 id="choose-grid-projection-and-anchor">Choose grid projection and anchor</h2>

In <strong class="w2d">Prefab Settings</strong> → <strong class="w2d">Grid</strong>, set the projection and grid size before painting a layer.

| Grid projection | Cell layout |
| --- | --- |
| Orthogonal | Axis-aligned rectangles. |
| IsometricDiamond | Diamond cells. Width and height set the projected proportions. |
| Hexagonal (Pointy Top) | Six neighbors with pointed top and bottom. |
| Hexagonal (Flat Top) | Six neighbors with horizontal top and bottom edges. |

In the tile’s placement settings, <strong class="w2d">Placement Anchor</strong> chooses the point of the placement frame aligned to the cell. <strong class="w2d">Placement Offset</strong> shifts that frame. For a tree, try a bottom-center anchor at the base of the trunk. Artwork can extend beyond that cell. <strong class="w2d">Footprint</strong> describes the authored dimensions without reserving neighboring cells or generating collision.

<h2 id="adjust-the-display-pivot-and-scale">Adjust the display pivot and scale</h2>

The Display settings adjust the picture inside its placement. Display Pivot picks the point that stays fixed while you scale. Offset moves the artwork after scaling, in tile-local centimeters. Positive X moves right and positive Y moves up.

Paint two copies of a tree. On a copy or brush override, set its display pivot at the base and increase Scale 2D. The crown should grow outward while the trunk stays planted. If both trees move off their cells, inspect Placement Offset before adding another display correction.

<p class="illustration" id="fig-4.5-01" lang="zh-CN"><code class="figure-id">FIG-4.5-01</code> （建议配图：同一格树木在修改 Display Pivot 和 Scale 2D 前后的对照，保留格子边界。）</p>
