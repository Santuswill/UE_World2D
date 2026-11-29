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
