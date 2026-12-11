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

<div id="fig-10.5-01"></div>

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

<h2 id="paint-and-query-numeric-masks">Paint and sample a numeric mask</h2>

For a value that varies across an area, such as encounter density, choose **Continuous Mask** on a PaintedArea and enable **Numeric Mask**. In the brush menu set **Target value** between 0 and 1. Set **Soft edge** to 0% for a hard boundary or increase it to blend toward the edge of a pen stroke. Hold **Shift** to erase. Overlapping strokes can build up the value. The mask stores 8-bit samples.

To read the authored map before spawning the level, load the Prefab, call **Create Prefab Asset Query**, and keep the returned object. Supply positions in centimeters on the Prefab's own plane. **Sample Mask** takes the mask's object ID and returns zero for unpainted space in a valid mask. Check the success pin to distinguish that result from an unknown ID. **Sample Mask Batch** preserves the order of the input positions. **Sample Masks at Position** returns all positive samples where several masks overlap.

To enumerate authored markers, call **Get Point Ids**, then **Get Definition** for each ID to read its Prefab-relative transform and object data. The query skips disabled and preview-only objects. Create a separate query for a nested Prefab's asset.
