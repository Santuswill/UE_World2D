---
title: "World2D Sprite Assets"
chapter: 3
order: 2
section: "3.2"
permalink: /rendering-and-visuals/images-sprites-and-source-regions/
---

Use a **World2D Sprite** when several Actors, Prefab objects or tiles need to share the same picture, pivot, attachment points or regions. Save those settings once on the asset, then assign it wherever the artwork appears.

<figure class="guide-figure guide-figure--screenshot" id="sprite-editor-preview">
  <a href="{{ '/assets/images/rendering-and-visuals/sprite-editor-preview.png' | relative_url }}" style="width: 100%;"><img src="{{ '/assets/images/rendering-and-visuals/sprite-editor-preview.png' | relative_url }}" width="1920" height="1039" style="width: 100%; height: auto;" alt="World2D Sprite editor showing a character cropped from a texture atlas, with the pivot at its feet and the atlas settings in Details."></a>
</figure>

## Which Sprite goes in this field?

| If you are editing… | Asset the field accepts | Where its settings apply |
| --- | --- | --- |
| A World2D Component with **Source Type → Sprite** | **World2D Sprite** (`UWorld2DSprite`) | World2D reads the asset’s image, sockets, picking and collision regions, and lighting settings. |
| A Paper 2D Sprite Component | **Paper Sprite** (`UPaperSprite`) | Paper 2D reads the asset’s source region, pivot, sockets, render geometry and collision settings. |

The two fields accept different asset types. To reuse artwork from a Paper Sprite in World2D, find its **Source Texture**, create a World2D Sprite from that texture and match its crop and pivot. Recreate any sockets or regions you need in the new asset. [Epic’s Paper 2D Sprite Editor reference](https://dev.epicgames.com/documentation/en-us/unreal-engine/paper-2d-sprite-editor-in-unreal-engine)

<h2 id="crop-a-sprite-from-a-texture-atlas">Create a Sprite from a texture or atlas</h2>

1. In the **Content Browser**, open the **World2D** asset menu, create a **World2D Sprite** and double-click it. In **Details → Image**, assign **Texture**.
2. For a whole image, choose **Texture Type → Single Texture**. For one frame in a sheet, choose **Texture Atlas**. **Atlas Origin** is the top-left pixel of the frame and **Atlas Size** is its width and height in pixels. For example, the third 32 × 32 cell in the first row of a sheet with no gaps starts at `(64, 0)`.
3. For a regular grid, set **Atlas Tile Size**, **Atlas Margin** and **Atlas Spacing** to match the sheet and click **Select Region** to pick the cell. Check all four edges in the preview before saving. If a neighboring frame appears, correct the crop before adjusting the display size.

<div id="fig-2.2-01"></div>

## Set the size, pivot and mirror

| Task | Setting in the Sprite editor | Check the result |
| --- | --- | --- |
| Set the default size | In **Image**, enter **Draw Size**, or use **UseTextureSize** to copy the pixel dimensions of the whole texture or selected atlas frame. **Draw Size Scale** multiplies both dimensions. | With a 32 × 48 crop, using its texture size and a scale of 2 gives a 64 × 96 drawing. |
| Place a character’s feet on the origin | In **PivotEdit**, drag the diamond to the feet, or set **Image → Pivot** to `(0.5, 1)` for bottom center. | Place the Sprite at floor level and check where the soles meet the floor. |
| Flip the artwork | Under **Image → Mirror**, set X to `-1` for a horizontal flip or Y to `-1` for a vertical flip. | The picture and its regions flip. Sockets and attached objects keep their positions. |

## Place a hand socket and preview an item

In **SocketEdit**, right-click the hand, choose **Add Socket** and rename it `Hand`. Select the socket to adjust its position, rotation and scale. Right-click it and choose **Attach Preview Asset** to check the grip with the item visible. To attach the item in play, use the same socket name on the child component or Prefab object. [Attach to a socket in a Prefab]({{ '/prefabs/choosing-a-prefab-object-type/' | relative_url }}#attach-to-a-socket)

When several assets use the same attachment point, right-click the socket and choose **Save Selected as New Socket Set**. Assign that **Socket Set** to another Sprite, then check the grip on the second picture. A local pose override lets that Sprite place the grip differently.

## Define picking and collision separately

For a tree that can be clicked on its leaves but only blocks movement at its trunk, enable **Selection → Enable Selection**. In **SelectionRegion**, choose **AlphaGrid** for the canopy silhouette. Switch to **BlockingRegion**, choose **Custom** for the **Collision Region**, and draw a box around the trunk. In **Collision Settings**, choose a profile that blocks the moving body. Test the tree in a planar World Units scene by picking a leaf, picking a transparent corner and walking toward the trunk.

| Geometry Type | When to use it |
| --- | --- |
| **SourceBoundingBox** | Use the entire source rectangle, including transparent pixels. Useful for a rectangular click target. |
| **TightBoundingBox** | Trim transparent margins with a single rectangle around pixels above **Alpha Threshold**. |
| **AlphaGrid** | Follow the silhouette while preserving holes and separate islands. Raise **Alpha Resolution** when small details disappear. |
| **PolygonWrap** | Build a single outer contour that fills holes and joins separate islands. Adjust **Polygon Tolerance** to simplify its outline. |
| **Custom** | Place boxes, circles or polygons by hand. For a side-view platform, use **One-Way Top** on a blocking shape to allow jumping through from below. |

## Set the layer, lighting and shadow shape

| Task | Where and how | Verify |
| --- | --- | --- |
| Set a drawing layer | Choose **Image → Layer Name** as the asset default. An instance can override this layer. | Place it beside an object on a different layer and check which draws in front. |
| Change how the picture receives light | Under **Lighting**, set **Receive Lighting**, **Receive Shadow** and **Lighting Channels**. Adjust the global or local multiplier, or set **Emissive Color** and **Emissive Intensity** for self-lit pixels. | Move a local light on a matching channel past the Sprite and compare the lit and shadowed areas. |
| Cast a shadow from part of the image | In **OcclusionRegion**, choose **Add Occluder** for a closed shape or **Add Segment** for an open edge. Under **Light Occlusion**, set its geometry, **Cast Shadow**, strength and shadow channels. | Choose **Preview Light** and move the light to check the shadow edge. |

To have a canopy cover a character walking behind it, set up a local occlusion region on the scene artwork. To have the canopy cast a shadow from a lamp, edit its light occluder here. [3.4 · Local occlusion]({{ '/rendering-and-visuals/layers-sorting-and-draw-order/' | relative_url }}#local-occlusion) · [9.3 · Light receivers and shadows]({{ '/lighting/light-receivers-filters-and-emissive-response/' | relative_url }})

## Use the Sprite in the scene

| Destination | Where to assign the asset | Verify |
| --- | --- | --- |
| Actor | Select **World2D Component → Details → Source**. Choose **Animation Mode → Direct**, set **Source Type → Sprite**, then assign the asset. | Check its size and pivot in the scene. |
| Prefab | In the **World2D Outliner**, choose **New Object → Sprite**, select the new row and assign the asset in **Details**. | Move the object in the Prefab viewport and check its alignment. |
| TileSet | Select a tile, set its **Source Type** to **Sprite** and assign the asset. Choose **From Source** collision to inherit its collision geometry. | Paint the tile on a Tile Layer and enable **Collision Shapes** to inspect the outline. |
