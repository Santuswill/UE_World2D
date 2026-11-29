---
title: "Tiles & Terrain"
chapter: 6
order: 0
permalink: /tiles-and-terrain/
---

Build reusable tiles and painting tools in the Content Browser. To lay out a level, open a World2D Prefab and paint onto a **TileLayer**. The Prefab stores the painted cells.

<h2 id="tile-and-terrain-assets">Tile and terrain assets</h2>

| Asset | What it does |
| --- | --- |
| **World2D Tile Set** | Defines each tile’s source, placement and collision. Edit it to change a shared tile, such as a stone platform. [6.1 · Choose a tile source]({{ '/tiles-and-terrain/from-source-art-to-a-painted-tile-layer/' | relative_url }}#choose-a-tile-source) |
| **World2D Tile Palette** | Collects tiles from one or more Tile Sets for painting. Use a **Random Tile** brush to vary grass by weight, or save a **Stamp** to paint a group of cells together. [6.3 · Create brushes]({{ '/tiles-and-terrain/tile-palettes-brushes-and-per-brush-overrides/' | relative_url }}#create-brushes-and-placement-overrides) |
| **World2D Terrain Set** | Defines terrain types and rules that choose a tile from its neighbors. Use it to paint a patch of ground and have its edges and corners follow the shape of the patch. [6.4 · Match terrain neighbors]({{ '/tiles-and-terrain/random-tiles-candidates-weights-and-preview/' | relative_url }}#match-terrain-neighbors) |

<figure class="guide-figure guide-figure--screenshot" id="tile-paint-overview">
  <a href="{{ '/assets/images/tiles-and-terrain/tile-paint-overview.png' | relative_url }}" style="width: 100%;"><img src="{{ '/assets/images/tiles-and-terrain/tile-paint-overview.png' | relative_url }}" width="1920" height="1039" style="width: 100%; height: auto;" alt="Tile Paint mode in the Prefab Editor with TileLayer_Ground selected, the Tile Browser on the left and painted platforms on the grid."></a>
</figure>

## Feature index

| Section | Jump to a task |
| --- | --- |
| [6.1 · TileSets, Sources & Atlas Editing]({{ '/tiles-and-terrain/from-source-art-to-a-painted-tile-layer/' | relative_url }}) | [Create a TileSet and layer]({{ '/tiles-and-terrain/from-source-art-to-a-painted-tile-layer/' | relative_url }}#create-a-tileset-and-layer) · [Edit tiles in the atlas or gallery]({{ '/tiles-and-terrain/from-source-art-to-a-painted-tile-layer/' | relative_url }}#edit-tiles-in-the-atlas-or-gallery) · [Choose a tile source]({{ '/tiles-and-terrain/from-source-art-to-a-painted-tile-layer/' | relative_url }}#choose-a-tile-source) |
| [6.2 · Grid Placement & Tile Appearance]({{ '/tiles-and-terrain/tile-placement-grid-anchor-and-placement-offset/' | relative_url }}) | [Choose grid projection and anchor]({{ '/tiles-and-terrain/tile-placement-grid-anchor-and-placement-offset/' | relative_url }}#choose-grid-projection-and-anchor) · [Adjust the display pivot and scale]({{ '/tiles-and-terrain/tile-placement-grid-anchor-and-placement-offset/' | relative_url }}#adjust-the-display-pivot-and-scale) |
| [6.3 · Palettes, Brushes & Layer Painting]({{ '/tiles-and-terrain/tile-palettes-brushes-and-per-brush-overrides/' | relative_url }}) | [Create brushes and placement overrides]({{ '/tiles-and-terrain/tile-palettes-brushes-and-per-brush-overrides/' | relative_url }}#create-brushes-and-placement-overrides) · [Paint and erase cells]({{ '/tiles-and-terrain/tile-palettes-brushes-and-per-brush-overrides/' | relative_url }}#paint-and-erase-cells) |
| [6.4 · Random Tiles & Terrain Rules]({{ '/tiles-and-terrain/random-tiles-candidates-weights-and-preview/' | relative_url }}) | [Weight random tile candidates]({{ '/tiles-and-terrain/random-tiles-candidates-weights-and-preview/' | relative_url }}#weight-random-tile-candidates) · [Match terrain neighbors]({{ '/tiles-and-terrain/random-tiles-candidates-weights-and-preview/' | relative_url }}#match-terrain-neighbors) |
| [6.5 · Tile Collision & One-Way Surfaces]({{ '/tiles-and-terrain/tile-collision-none-cell-and-from-source/' | relative_url }}) | [Choose tile collision geometry]({{ '/tiles-and-terrain/tile-collision-none-cell-and-from-source/' | relative_url }}#choose-tile-collision-geometry) · [Build solid and one-way platforms]({{ '/tiles-and-terrain/tile-collision-none-cell-and-from-source/' | relative_url }}#build-solid-and-one-way-platforms) |
