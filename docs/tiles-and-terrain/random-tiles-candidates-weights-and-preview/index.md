---
title: "Terrain Sets, Neighbor Rules & Prefab Painting"
chapter: 6
order: 4
section: "6.4"
permalink: /tiles-and-terrain/random-tiles-candidates-weights-and-preview/
---

Define terrain types and neighbor rules in a Terrain Set. Paint terrain types onto a Prefab layer to have the edges, corners and interiors update together.

<figure class="guide-figure guide-figure--screenshot" id="terrain-set-editor">
  <a href="{{ '/assets/images/tiles-and-terrain/terrain-set-editor.png' | relative_url }}" style="width: 100%;"><img src="{{ '/assets/images/tiles-and-terrain/terrain-set-editor.png' | relative_url }}" width="1920" height="1040" style="width: 100%; height: auto;" alt="Terrain Set editor showing color-coded tile neighbors in Match Corners and Sides mode."></a>
</figure>

<h2 id="define-terrain-types">Define terrain types and import tiles</h2>

1. Create a **World2D Terrain Set** in the Content Browser. In its **Details**, choose a **Grid Projection** compatible with the destination layer. For a hexagonal grid, match the pointy-top or flat-top orientation.
2. Under **Terrains**, add a named type such as `Ground` and give it a distinct editor color. Add a second type when tiles need a transition between two materials. The colors help you read the rules in the editor.
3. Right-click the **Terrain Tiles** canvas and choose **Import from TileSet / TilePalette…**. Include artwork for the interior, exposed sides and corners. Drag entries to organize them on the canvas. Each entry carries its own neighbor markings in this Terrain Set.

<h2 id="match-terrain-neighbors">Mark tile centers, edges and corners</h2>

For a square platform, start with **Grid Layout → Standard** and **Match Mode → Match Corners and Sides**. Set **TerrainBrush** to `Ground` and enable **Show Terrain Colors**. Alt-left-click a region of the tile to mark it, or Alt-right-click to clear its marking.

| Marking | When the tile matches |
| --- | --- |
| Named terrain | In Standard layout, the center identifies the tile’s terrain. A marked neighbor must contain that particular terrain. |
| **Empty** | The marked neighbor must be vacant. Use it above the artwork for an exposed top edge. |
| **Any** | The neighbor must contain terrain of any type. |
| Cleared neighbor | Both vacant and occupied cells are allowed at this position. |

For a top-edge tile, mark the center and lower neighbor as `Ground` and the upper neighbor as **Empty**. For an upper-left corner, also mark the left neighbor **Empty**. For an interior tile, require `Ground` on the surrounding sides. More specific matches take precedence. Use **Weight** to vary the artwork among equally specific matches.

On a square Standard grid, **Match Sides** and **Match Corners** limit which neighbors count. **Dual Grid** uses a different layout: each square display tile reads four logical terrain samples at its corners. Choose the layout that matches how your tiles were drawn before marking the set.

<div id="fig-4.9-01"></div>

<h2 id="paint-terrain-in-a-prefab">Paint a Terrain layer in a Prefab</h2>

1. In the Prefab’s **Designer**, create a new **TileLayer** and select it. Set its **Mode** to **Terrain**. Use a fresh layer when you want to keep existing hand-painted tiles: switching an existing layer to Terrain clears its stored visual tiles.
2. In **Tile Layer Details → Terrain → Terrain Set**, assign the saved asset. Click **Tile Paint**, open **Tile Browser → Paint** and use the **Terrain** dropdown to choose `Ground`. This brush paints the terrain type into logical cells. The layer resolves the visible tiles from their neighbors.
3. Use **Rect (3)** to paint a solid patch at least three cells wide and high. Check the center, straight edge and corner. Right-click with **Pen (1)** to erase one edge cell and watch the adjoining tiles update. Save the Prefab.
4. If terrain painting is unavailable, check the layer mode, assigned set and grid projection. If an edge or corner uses the wrong tile, compare its actual neighbors with the candidate’s markings and the set’s **Match Mode**.

<figure class="guide-figure guide-figure--screenshot" id="terrain-layer-paint-preview">
  <a href="{{ '/assets/images/tiles-and-terrain/tile-paint-overview.png' | relative_url }}" style="width: 100%;"><img src="{{ '/assets/images/tiles-and-terrain/tile-paint-overview.png' | relative_url }}" width="1920" height="1039" style="width: 100%; height: auto;" alt="PF_Platformer in Tile Paint mode with TileLayer_Ground selected, the Ground terrain brush active and painted platforms visible on the grid."></a>
</figure>

<span id="fig-4.8-01"></span><span id="weight-random-tile-candidates"></span>

For weighted palette brushes, see [6.3 · Create a weighted Random Tile]({{ '/tiles-and-terrain/tile-palettes-brushes-and-per-brush-overrides/' | relative_url }}#weight-random-tile-candidates).
