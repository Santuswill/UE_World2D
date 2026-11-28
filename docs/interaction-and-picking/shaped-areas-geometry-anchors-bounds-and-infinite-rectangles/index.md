---
title: "Shape Areas, Painted Areas & Triggers"
chapter: 7
order: 3
section: "7.3"
permalink: /interaction-and-picking/shaped-areas-geometry-anchors-bounds-and-infinite-rectangles/
---

Define the zone in the Prefab Editor. Configure the entering body and subscribe to the area events needed by gameplay.

<h2 id="define-a-geometric-area">Define a geometric area</h2>

In the Prefab Outliner, add <strong class="w2d">New Object</strong> → <strong class="w2d">ShapeArea</strong>. Select its geometry in Details, then edit it in the viewport.

| Shape | How to define it |
| --- | --- |
| Circle | Place the center and set its radius. |
| Rectangle | Choose the anchor and adjust the corners or half size. Use a finite rectangle for camera bounds. |
| Polygon | Move vertices around the boundary of an irregular straight-edged zone. |
| Sector | Set the radius and opening angle to cover a wedge. |

For a rectangle, <strong class="w2d">Infinite X</strong> extends its horizontal span and <strong class="w2d">Infinite Y</strong> extends its vertical span. Enable a collision profile when the shape should also take part in physical contacts.

<p class="illustration" id="fig-10.5-01" lang="zh-CN"><code class="figure-id">FIG-10.5-01</code> （建议配图：选中矩形 Shaped Area，在 Details 中标出 Anchor、两个角点和 Extent Mode。）</p>

<h2 id="paint-an-irregular-area">Paint an irregular area</h2>

In the Prefab Outliner, add <strong class="w2d">PaintedArea</strong>, select it and use <strong class="w2d">Edit Area</strong>. Choose the storage mode before painting.

| Storage | Use it for | Set the resolution with |
| --- | --- | --- |
| Grid Cells | Blocky boundaries aligned to a grid | <strong class="w2d">Cell Size</strong> |
| Continuous Mask | A fine outline or narrow gap | <strong class="w2d">Mask Sample Size</strong> |

For a courtyard around a pond, paint the bank and erase the water. Check one point on the bank, one in the hole and one along a narrow passage. For a roaming agent, also check that its entire footprint fits.

<h2 id="detect-entry-stay-and-exit">Detect entry, stay and exit</h2>

Choose Reference Point for an area that should react when a character’s designated point crosses the boundary. Choose the collision-shape trigger when the character’s footprint should count. Enable area detection on the participating body and check both use the same plane.

Bind Area Entered and Area Left for a prompt. Enable the Stay event only when something must repeat while the <strong class="ue">Actor</strong> remains inside, then choose a Stay Event Interval. Test a large character stepping in just far enough for its edge to cross while its center stays outside.
