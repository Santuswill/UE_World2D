---
title: "Shaped Areas: Geometry, Anchors, Bounds & Infinite Rectangles"
chapter: 10
order: 5
section: "10.5"
permalink: /interaction-and-picking/shaped-areas-geometry-anchors-bounds-and-infinite-rectangles/
---

Use a <strong class="w2d">Shaped Area</strong> for a rectangle, circle, sector or polygon that the game must query. For a rectangle, choose its Anchor, then adjust Top Left, Bottom Right or Half Size. The values describe the same shape. Moving the opposite corner is a convenient way to keep the chosen anchor in place.

Extent Mode applies to rectangles. Infinite X extends the top and bottom edges sideways. Infinite Y extends the left and right edges vertically. Enable a Collision Profile when the area should create a physical boundary. For camera limits, use a finite rectangle with Get Area Bounds 2D.

<p class="illustration" id="fig-10.5-01" lang="zh-CN"><code class="figure-id">FIG-10.5-01</code> （建议配图：选中矩形 Shaped Area，在 Details 中标出 Anchor、两个角点和 Extent Mode。）</p>
