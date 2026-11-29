---
title: "TileSets, Sources & Atlas Editing"
chapter: 6
order: 1
section: "6.1"
permalink: /tiles-and-terrain/from-source-art-to-a-painted-tile-layer/
---

Open the TileSet to choose the artwork or gameplay object that each tile supplies.

<figure class="guide-figure guide-figure--screenshot" id="tile-set-editor">
  <a href="{{ '/assets/images/tiles-and-terrain/tile-set-editor.png' | relative_url }}" style="width: 100%;"><img src="{{ '/assets/images/tiles-and-terrain/tile-set-editor.png' | relative_url }}" width="1920" height="1038" style="width: 100%; height: auto;" alt="Tile Set editor showing the selected atlas region and its tile properties."></a>
</figure>

<h2 id="create-a-tileset-and-layer">Create a TileSet and layer</h2>

Think of a <strong class="w2d">TileSet</strong> as the list of tiles, a <strong class="w2d">Tile Palette</strong> as the tray of brushes you paint with, and a <strong class="w2d">Tile Layer</strong> as the cells in a particular scene. Editing a tile definition can affect many cells. Painting a different tile in one cell changes that placement.

Create a TileSet and add one piece of artwork. Add that tile to a palette. In a <strong class="w2d">Prefab</strong>, create a Tile Layer, choose the intended grid and paint a short row with the palette entry. Start with one tile so that spacing problems are easy to see.

<div id="fig-4.1-01"></div>

<h2 id="edit-tiles-in-the-atlas-or-gallery">Edit tiles in the atlas or gallery</h2>

Open the <strong class="w2d">TileSet</strong> and select a tile to see its <strong class="ue">Details</strong> on the right. Click the empty background to edit the TileSet itself. Use the atlas view to compare a tile with its source pixels. Turn on Tile Gallery to arrange the tiles you have already created into a regular display.

In Tile Gallery, drag a selection box or use Ctrl to build a selection. Edit a shared field, such as a placement offset, and inspect two of the selected tiles. Tile Gallery starts off when the asset opens again.

<div id="fig-4.2-01"></div>

<h2 id="choose-a-tile-source">Choose a tile source</h2>

In the TileSet editor, select a tile and choose its source in <strong class="ue">Details</strong>. The source belongs to the shared definition.

| Source Type | Use it for | What to assign |
| --- | --- | --- |
| Texture | Static artwork or one atlas cell | Assign the texture and crop the source rectangle if needed. |
| Sprite | Reusable artwork with authored regions | Assign the Sprite. Choose <strong class="w2d">From Source</strong> collision when the tile should use its outline. |
| Sequence | Animated tiles, such as water | Assign the Sequence, set the play rate and vary its starting phase for adjacent cells. |
| Prefab | Place a small reusable layout at a cell | Assign the child Prefab and align its pivot to the cell anchor. |
| Actor | Interactive tiles with independent logic | Assign an Actor class and configure the gameplay in that class. |
