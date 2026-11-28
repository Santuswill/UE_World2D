---
title: "Tile Placement: Grid, Anchor & Placement Offset"
chapter: 4
order: 4
section: "4.4"
permalink: /tiles-and-terrain/tile-placement-grid-anchor-and-placement-offset/
---

Choose the grid projection first: Orthogonal for a rectangular grid, IsometricDiamond for a diamond layout, or a pointy-top or flat-top hex grid. Choose the layer’s grid size before filling a large area. Place one tile beside another and check that their contact edges line up. Placement Anchor picks the point of the fixed placement frame that meets the cell anchor. Placement Offset shifts that frame.

For a tree, try a bottom-center placement anchor so the trunk meets the intended ground point. A large drawing may extend over neighboring cells. Footprint is authoring information and does not reserve those neighbors or create collision by itself.
