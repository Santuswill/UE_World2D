---
title: "Prefab Grids, Tile Placement & Alignment"
chapter: 6
order: 1
section: "6.1"
permalink: /tiles-and-terrain/tile-placement-grid-anchor-and-placement-offset/
---

The Prefab grid locates a cell. Placement fields align a tile to that cell, and display fields position the artwork inside the placement.

<h2 id="choose-grid-projection-and-anchor">Set the grid and placement anchor</h2>

In <strong class="w2d">Prefab Settings</strong> → <strong class="w2d">Grid</strong>, set the projection and grid size before painting a layer.

| Grid projection | Cell layout |
| --- | --- |
| Orthogonal | Axis-aligned rectangles. |
| IsometricDiamond | Diamond cells. Width and height set the projected proportions. |
| Hexagonal (Pointy Top) | Six neighbors with pointed top and bottom. |
| Hexagonal (Flat Top) | Six neighbors with horizontal top and bottom edges. |

In the tile’s placement settings, <strong class="w2d">Placement Anchor</strong> chooses the point of the placement frame aligned to the cell. <strong class="w2d">Placement Offset</strong> shifts that frame. For a tree, try a bottom-center anchor at the base of the trunk. Artwork can extend beyond that cell. <strong class="w2d">Footprint</strong> describes the authored dimensions without reserving neighboring cells or generating collision.

<h2 id="adjust-the-display-pivot-and-scale">Align and scale the artwork</h2>

The Display settings adjust the picture inside its placement. Display Pivot picks the point that stays fixed while you scale. Offset moves the artwork after scaling, in tile-local centimeters. Positive X moves right and positive Y moves up.

Paint two copies of a tree. On a copy or brush override, set its display pivot at the base and increase Scale 2D. The crown should grow outward while the trunk stays planted. If both trees move off their cells, inspect Placement Offset before adding another display correction.

<div id="fig-4.5-01"></div>

<h2 id="draw-a-runtime-grid">Draw a grid during play</h2>

Add **Grid** to the Prefab Outliner, or add a **World2D Grid Component** to an Actor Blueprint. Set **Projection** and **Grid Size** to match your board. **Grid Stretch** scales the layout independently of the artwork. For example, `(1, 0.5)` halves the spacing along the grid's vertical axis. Set the line width in screen pixels so the grid stays legible as the camera zooms.

Leave **Clip → Mode** at **Infinite** for an open board. Choose **Rectangle** and enter its half extent for a finite board, or choose **Area** and supply a Prefab Area reference for an irregular boundary. The grid draws guide lines. To place a marker under the cursor, pass the world position to **Get Grid Cell At World Position**, then pass the returned cell to **Get Grid Cell Center World**.

<h2 id="color-grid-overlay-chunks">Color cells on an orthogonal grid</h2>

For a heatmap or range display, keep a **World2D Grid Changes** value with the cell data and a **World2D Grid Overlay** value for each display. Call **Mark Grid Cell Changed** when a cell changes. At refresh, call **Collect Overlay Chunks** with the data source, grid and camera. Each returned coordinate is the origin of a visible 32 × 32 chunk that needs new colors.

For each origin, call **Submit Overlay Chunk** with 1,024 colors. Write local cell `(x, y)` at index `x + 32 * y`. An empty array clears the whole chunk to transparent. Set the layer name and order to place the colors above the terrain. Call **Release Grid Overlay** when the display closes.
