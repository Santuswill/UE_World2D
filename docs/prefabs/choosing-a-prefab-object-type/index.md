---
title: "Prefab Object Types & Hierarchy"
chapter: 2
order: 3
section: "2.3"
permalink: /prefabs/choosing-a-prefab-object-type/
---

Open a Prefab in <strong class="ue">Designer</strong>, right-click in the <strong class="w2d">World2D Outliner</strong>, and choose <strong class="w2d">New Object</strong>. Select the new row to edit it in <strong class="ue">Details</strong>. To add a region to an image, select the parent Image before opening the menu.

## New Object menu

| Menu group | Type | Use it for | How to use it |
| --- | --- | --- | --- |
| Simple | `Image` | A single picture or a solid rectangle | Set <strong class="w2d">Texture</strong> and <strong class="w2d">Draw Size</strong>. For a solid rectangle, leave Texture empty and set <strong class="w2d">Tint</strong>. |
| Simple | `ImageRegion` | A clickable or hoverable part of an image | Select the parent Image, add the region, then paint the part that should respond to the pointer. |
| Simple | `ImageOcclusionRegion` | Artwork that covers a passing character, such as a tree canopy | Select the parent Image, add the region, then paint the part that should appear in front of the character. |
| Simple | `TiledTexture` | A repeating backdrop or floor texture | Assign <strong class="w2d">Texture</strong>. In <strong class="w2d">Tiling</strong>, choose the repeat axes and set the extent to cover. |
| Simple | `Sprite` | Artwork with an authored source region, pivot, sockets or collision | Assign a <strong class="w2d">Sprite</strong> asset and position it in the viewport. |
| Simple | `Sequence` | A frame animation | Assign a <strong class="w2d">Sequence</strong> asset. Set <strong class="w2d">Auto Play Sequence</strong>, <strong class="w2d">Loop Sequence</strong> and <strong class="w2d">Sequence Play Rate</strong> for this placement. |
| Simple | `Light` | A local light source | Position the light, then adjust its color, radius and intensity. |
| Complex | `Actor` | A guard, switch or other object with its own Blueprint logic | Assign <strong class="w2d">Actor Class</strong> and set its instance-editable properties. |
| Complex | `Prefab` | A reusable layout inside another layout | Assign <strong class="w2d">Prefab Asset</strong> and position the child layout. Use <strong class="w2d">Parameter Overrides</strong> to customize this copy. |
| Complex | `TileLayer` | A grid map painted by hand or with terrain rules | Select the layer, turn on <strong class="w2d">Tile Paint</strong>, choose a tile or terrain brush, and paint cells in the viewport. |
| Complex | `Generator` | Repeated placements, such as trees along a path | Set up candidate templates, weights and a layout. Inspect the preview, click <strong class="w2d">Generate</strong>, then save. |
| Spatial | `Group` | A common origin for objects that move together | Attach the objects to the Group, then move or rotate the Group. |
| Spatial | `Point` | A single location, such as a spawn point or destination | Position the point. Give it a gameplay <strong class="w2d">Name</strong> or <strong class="w2d">Tags</strong> if a Blueprint needs to find it. |
| Spatial | `Route` | Ordered waypoints for patrol or travel | Select <strong class="w2d">Edit Route</strong>, lay out the points in order, then give the moving character a reference to the Route. |
| Spatial | `ShapeArea` | A circle, rectangle or polygon for a trigger or spatial query | Choose the shape, then set its dimensions or edit its vertices. |
| Spatial | `PaintedArea` | An irregular area, such as the walkable strip along a shore | Choose <strong class="w2d">Grid Cells</strong> or <strong class="w2d">Mask</strong>, then paint the area’s coverage. |
| Spine | `Spine` | A skeletal animation supplied by the optional World2DSpine plugin | Enable World2DSpine. In <strong class="w2d">Direct</strong> mode, assign <strong class="w2d">Skeleton</strong> and choose <strong class="w2d">Initial Animation</strong>. |

For a visible board, choose **Grid** in the New Object menu. Configure its projection and clipping in Details. [Draw a grid during play]({{ '/tiles-and-terrain/tile-placement-grid-anchor-and-placement-offset/' | relative_url }}#draw-a-runtime-grid). A **TileLayer** can also [generate tiles from a provider]({{ '/tiles-and-terrain/tile-palettes-brushes-and-per-brush-overrides/' | relative_url }}#generate-and-stream-auto-tiles).

## Attach to a parent

1. In the <strong class="w2d">Prefab Editor</strong> → <strong class="w2d">World2D Outliner</strong>, right-click the child, choose <strong class="w2d">Attach To</strong>, then choose the parent. The child keeps its current placement and appears indented under the parent.
2. Select the child. In <strong class="ue">Details</strong> → <strong class="w2d">Transform</strong>, set <strong class="w2d">Location</strong>, <strong class="w2d">Angle</strong> and <strong class="w2d">Scale</strong> relative to its parent. For a root object, these values are relative to the Prefab origin.
3. Move the parent in the viewport. Its children follow together. To make a child independent, right-click its row and choose <strong class="w2d">Move to Prefab Root</strong>. A bound image region must stay with its source image.

## Attach to a socket

Attach the item to the object that supplies the socket. On the child, open <strong class="ue">Details</strong> → <strong class="w2d">Hierarchy</strong> → <strong class="w2d">Attach Socket Name</strong> and choose the socket. Set the child’s local location to zero to align its origin with the socket, then adjust the offset to fit. With <strong class="w2d">None</strong> selected, the offset is measured from the parent origin.

<div id="fig-3.4-01"></div>
