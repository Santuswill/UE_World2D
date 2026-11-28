---
title: "Building Solid Ground and One-Way Platform Tiles"
chapter: 4
order: 11
section: "4.11"
permalink: /tiles-and-terrain/building-solid-ground-and-one-way-platform-tiles/
---

For solid ground, use a blocking cell profile or a solid source shape. For a platform you can jump through, open its source Sprite, give it a blocking shape and set that shape’s Surface Mode to One-Way Top. Use From Source on the tile so the layer keeps the surface setting.

Build a short test ledge over solid ground in a side-view scene. Jump through it from below, land on top, then walk off either end. Test with an ordinary solid block beside it to confirm that only the platform is passable from below. See <a href="{{ '/collision-and-movement/landing-on-and-dropping-through-one-way-platforms/' | relative_url }}">5.8 · Landing on and Dropping Through One-Way Platforms</a> for the player input.

<p class="illustration" id="fig-4.11-01" lang="zh-CN"><code class="figure-id">FIG-4.11-01</code> （建议配图：对照 Sprite 的 One-Way Top、Tile 的 From Source 和 Prefab 中平台上表面轮廓。）</p>
