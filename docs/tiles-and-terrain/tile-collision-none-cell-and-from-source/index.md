---
title: "Tile Collision: None, Cell & From Source"
chapter: 6
order: 10
section: "6.10"
permalink: /tiles-and-terrain/tile-collision-none-cell-and-from-source/
---

Open a tile’s Collision category. For a texture tile, choose None for decoration or Cell for a solid grid cell. With Cell selected, choose a Cell Collision Profile such as BlockAll, or choose Custom to edit responses. You can make a simple floor without one Sprite asset per tile.

For Sprite and Sequence tiles, From Source uses the source’s authored collision. Choose this for a shaped platform. Enable <strong class="w2d">Collision Shapes</strong> in the <strong class="w2d">Prefab</strong> and inspect the outer edges of the floor. Walk across a seam, then test an intentionally empty cell.
