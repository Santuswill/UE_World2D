---
title: "Tile Collision & One-Way Surfaces"
chapter: 6
order: 5
section: "6.5"
permalink: /tiles-and-terrain/tile-collision-none-cell-and-from-source/
---

Choose collision on the tile definition. For custom outlines and one-way surfaces, configure its source asset as well.

<h2 id="choose-tile-collision-geometry">Choose tile collision geometry</h2>

Select the tile in the TileSet editor and expand <strong class="w2d">Collision</strong>.

| Mode | Result | When to use it |
| --- | --- | --- |
| None | Adds no tile collision. | Decoration or empty space. |
| Cell | Uses the grid cell as a collision shape. | For a rectangular stone floor, choose a blocking <strong class="w2d">Cell Collision Profile</strong>, or <strong class="w2d">Custom</strong> for individual responses. |
| From Source | Uses geometry supplied by the source asset. | For a Sprite or Sequence tile, author the shape on the source. A texture tile offers None and Cell. |

In the Prefab viewport, enable <strong class="w2d">Collision Shapes</strong> and inspect cell seams and deliberate gaps.

<h2 id="build-solid-and-one-way-platforms">Build solid and one-way platforms</h2>

For solid ground, use a blocking cell profile or a solid source shape. For a platform you can jump through, open its source Sprite, give it a blocking shape and set that shape’s Surface Mode to One-Way Top. Use From Source on the tile so the layer keeps the surface setting.

Build a short test ledge over solid ground in a side-view scene. Jump through it from below, land on top, then walk off either end. Test with an ordinary solid block beside it to confirm that only the platform is passable from below. See <a href="{{ '/collision-and-movement/gravity-jump-speed-hold-time-and-estimated-height/' | relative_url }}#drop-through-a-platform">5.4 · Drop through a platform</a> for the player input.

<p class="illustration" id="fig-4.11-01" lang="zh-CN"><code class="figure-id">FIG-4.11-01</code> （建议配图：对照 Sprite 的 One-Way Top、Tile 的 From Source 和 Prefab 中平台上表面轮廓。）</p>
