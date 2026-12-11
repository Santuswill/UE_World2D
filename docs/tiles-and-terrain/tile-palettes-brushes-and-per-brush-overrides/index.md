---
title: "Tile Palettes, Random Tiles & Prefab Painting"
chapter: 6
order: 3
section: "6.3"
permalink: /tiles-and-terrain/tile-palettes-brushes-and-per-brush-overrides/
---

Build a Tile Palette of hand-picked tiles, weighted Random Tiles and reusable stamps. In the Prefab Editor, use these brushes to paint a Manual TileLayer.

<figure class="guide-figure guide-figure--screenshot" id="tile-palette-editor">
  <a href="{{ '/assets/images/tiles-and-terrain/tile-palette-editor.png' | relative_url }}" style="width: 100%;"><img src="{{ '/assets/images/tiles-and-terrain/tile-palette-editor.png' | relative_url }}" width="1920" height="1036" style="width: 100%; height: auto;" alt="Tile Palette editor showing a Random Tile brush and the weights of its four candidates."></a>
</figure>

<h2 id="create-brushes-and-placement-overrides">Build a palette and set brush overrides</h2>

1. In the Content Browser, create a **World2D Tile Palette** and open it. Drag a Tile Set onto the palette canvas, or right-click and choose **Import From TileSet…**. Repeat to collect tiles from several sets.
2. Drag entries next to each other to organize the palette. Their canvas positions affect the browser layout. Select an entry to inspect its brush properties in **Details**. Use a flip or display override for a variation such as a smaller tree. Edit the original Tile Set when every use of the tile should change.
3. To author a tile inside this palette, right-click the canvas, choose **Add Custom Tile** and assign its source in **Details**. Save the palette before using it in a Prefab.

**Display Name** belongs to the palette entry. Give an imported brush a name such as `Winter pine` to distinguish it from another brush in the same palette. Its source tile keeps its original name and stable **Tile ID**. Clear Display Name to show that ID again.

<h2 id="weight-random-tile-candidates">Create a weighted Random Tile</h2>

Ctrl-click the candidate tiles on the palette canvas, right-click and choose **Create Random Tile…**. Click an open spot on the palette canvas to place the brush, then select it to edit its properties in **Details**. Enable **Pick Entries** to add more tiles from the canvas.

| Setting | What it controls |
| --- | --- |
| **Entries → Weight** | Relative chance among candidates. Give grass a weight of 3 and flowers a weight of 1 for roughly three grass tiles per flower over many placements. A weight of 0 excludes a candidate. |
| **Placement Probability** | Chance that a stroke places anything at a cell. Set it to 1 for continuous coverage, or try 0.3 to scatter decoration. |
| **Random Flip X / Y** | Allow the chosen tile to flip along the selected axis. Use this for foliage whose silhouette can vary. |
| **Only Empty** | Preserve occupied destination cells when painting the brush. |

The palette preview cycles through candidates. Paint a patch in the Prefab to check the actual distribution. Each painted cell keeps the result chosen for that placement.

<div id="fig-4.8-01"></div>

<h2 id="paint-and-erase-cells">Paint a Manual layer in a Prefab</h2>

1. Open the Prefab in **Designer**. In the World2D Outliner, select a **TileLayer**, or create one with **New Object → TileLayer**. Choose **Manual** for the layer’s **Mode**.
2. Click **Tile Paint** in the toolbar. In the **Tile Browser → Paint** tab, choose your asset in **Palette**, then click an ordinary tile or a Random Tile brush.
3. Left-drag in the viewport to paint and right-drag to erase. Use **Pen (1)** for individual cells, **Line (2)** for a ledge, **Rect (3)** for a filled rectangle, or **Fill (4)** for a connected area of matching cells. **Fill Min** and **Fill Max** bound a flood fill.
4. Paint ground and decoration on separate layers if they need different sorting or collision. Toggle **Collision Shapes** to check the ground, then save the Prefab to keep the painted cells.

<div id="fig-4.7-01"></div>

<h2 id="capture-a-stamp">Save a group of cells as a Stamp</h2>

Paint a short platform with both end caps. Switch to **Select** and select its cells in the viewport. Right-click the selection and choose **Use Selection As Temporary Brush** to repeat it immediately, or **Save Selection To Palette…** and click a position on the palette canvas. Select the saved Stamp in the Tile Browser and click in the viewport to place the whole arrangement. Save the palette to reuse the Stamp in another Prefab.

<h2 id="generate-and-stream-auto-tiles">Generate and stream an Auto layer</h2>

1. On a **TileLayer**, set **Mode** to **Auto** and assign a **Provider Class** derived from **World2D Tile Provider**. Use **Initialize Provider** to cache the data the layer needs. Check **Is Editor Preview** before accessing a running game or its save data.
2. Implement **Resolve Tile** to return a tile for the requested coordinate. **Get Palette Tile** reads a brush by entry index and preserves its display overrides. **Find Palette Tile** looks up a stable tile ID and accepts a definition owner when two sources reuse an ID. **Get Tile Definition Data** reads a copy of the definition's custom data. To resolve a chunk in one call, implement **Resolve Tiles** and return one result per input coordinate, in the same order.
3. With **Stream By View** enabled, choose a **Policy**, or leave it at **None** and set the load and unload multipliers. A larger unload window keeps cells alive as the camera moves near an edge. For a small board that should stay loaded without a camera, enable **Limit Auto Bounds**, set the inclusive cell range, then turn off **Stream By View**.
4. For a tile drawn across several cells, set **Max Footprint** to the largest footprint the provider returns. A 3 × 2 mountain can then appear when only its far edge enters view. **Allowed Area** filters by the center of the anchor cell. Read the definition's dimensions with **Get Tile Footprint** if gameplay also needs them.

**Unload Actor Tiles** is off by default so moving Actors can keep their identity away from their home cell. Enable it for fixed scenery that can be recreated. Once the anchor leaves every retention window, the Actor is destroyed and the provider is queried on return. Store persistent changes such as an opened chest in your game data. Call **Invalidate Tile** after changing the data for one cell. **Set Auto Streaming** overrides streaming settings on a live layer and **Reset Auto Streaming** restores the authored settings.
