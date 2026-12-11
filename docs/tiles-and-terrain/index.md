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
| **World2D Tile Set** | Defines each tile’s source, placement and collision. Edit it to change a shared tile, such as a stone platform. [6.2 · Choose a tile source]({{ '/tiles-and-terrain/from-source-art-to-a-painted-tile-layer/' | relative_url }}#choose-a-tile-source) |
| **World2D Tile Palette** | Collects tiles from one or more Tile Sets for painting. Use a **Random Tile** brush to vary grass by weight, or save a **Stamp** to paint a group of cells together. [6.3 · Build a palette]({{ '/tiles-and-terrain/tile-palettes-brushes-and-per-brush-overrides/' | relative_url }}#create-brushes-and-placement-overrides) |
| **World2D Terrain Set** | Defines terrain types and rules that choose a tile from its neighbors. Use it to paint a patch of ground and have its edges and corners follow the shape of the patch. [6.4 · Mark terrain rules]({{ '/tiles-and-terrain/random-tiles-candidates-weights-and-preview/' | relative_url }}#match-terrain-neighbors) |

<figure class="guide-figure guide-figure--screenshot" id="tile-paint-overview">
  <a href="{{ '/assets/images/tiles-and-terrain/tile-paint-overview.png' | relative_url }}" style="width: 100%;"><img src="{{ '/assets/images/tiles-and-terrain/tile-paint-overview.png' | relative_url }}" width="1920" height="1039" style="width: 100%; height: auto;" alt="Tile Paint mode in the Prefab Editor with TileLayer_Ground selected, the Tile Browser on the left and painted platforms on the grid."></a>
</figure>

For a board drawn during play, see [runtime grids]({{ '/tiles-and-terrain/tile-placement-grid-anchor-and-placement-offset/' | relative_url }}#draw-a-runtime-grid) and [cell color overlays]({{ '/tiles-and-terrain/tile-placement-grid-anchor-and-placement-offset/' | relative_url }}#color-grid-overlay-chunks). To generate terrain from game data as the camera moves, see [Auto TileLayer providers and streaming]({{ '/tiles-and-terrain/tile-palettes-brushes-and-per-brush-overrides/' | relative_url }}#generate-and-stream-auto-tiles).

## Feature index

| Section | Jump to a task |
| --- | --- |
| [6.1 · Prefab Grids, Tile Placement & Alignment]({{ '/tiles-and-terrain/tile-placement-grid-anchor-and-placement-offset/' | relative_url }}) | [Set the grid and placement anchor]({{ '/tiles-and-terrain/tile-placement-grid-anchor-and-placement-offset/' | relative_url }}#choose-grid-projection-and-anchor) · [Align and scale the artwork]({{ '/tiles-and-terrain/tile-placement-grid-anchor-and-placement-offset/' | relative_url }}#adjust-the-display-pivot-and-scale) |
| [6.2 · Tile Sets, Atlas Regions & Tile Sources]({{ '/tiles-and-terrain/from-source-art-to-a-painted-tile-layer/' | relative_url }}) | [Create a Tile Set from an atlas]({{ '/tiles-and-terrain/from-source-art-to-a-painted-tile-layer/' | relative_url }}#create-a-tileset-and-layer) · [Edit tile regions in the atlas and gallery]({{ '/tiles-and-terrain/from-source-art-to-a-painted-tile-layer/' | relative_url }}#edit-tiles-in-the-atlas-or-gallery) · [Choose a tile source]({{ '/tiles-and-terrain/from-source-art-to-a-painted-tile-layer/' | relative_url }}#choose-a-tile-source) |
| [6.3 · Tile Palettes, Random Tiles & Prefab Painting]({{ '/tiles-and-terrain/tile-palettes-brushes-and-per-brush-overrides/' | relative_url }}) | [Build a palette and set brush overrides]({{ '/tiles-and-terrain/tile-palettes-brushes-and-per-brush-overrides/' | relative_url }}#create-brushes-and-placement-overrides) · [Create a weighted Random Tile]({{ '/tiles-and-terrain/tile-palettes-brushes-and-per-brush-overrides/' | relative_url }}#weight-random-tile-candidates) · [Paint a Manual layer in a Prefab]({{ '/tiles-and-terrain/tile-palettes-brushes-and-per-brush-overrides/' | relative_url }}#paint-and-erase-cells) · [Save a group of cells as a Stamp]({{ '/tiles-and-terrain/tile-palettes-brushes-and-per-brush-overrides/' | relative_url }}#capture-a-stamp) |
| [6.4 · Terrain Sets, Neighbor Rules & Prefab Painting]({{ '/tiles-and-terrain/random-tiles-candidates-weights-and-preview/' | relative_url }}) | [Define terrain types and import tiles]({{ '/tiles-and-terrain/random-tiles-candidates-weights-and-preview/' | relative_url }}#define-terrain-types) · [Mark tile centers, edges and corners]({{ '/tiles-and-terrain/random-tiles-candidates-weights-and-preview/' | relative_url }}#match-terrain-neighbors) · [Paint a Terrain layer in a Prefab]({{ '/tiles-and-terrain/random-tiles-candidates-weights-and-preview/' | relative_url }}#paint-terrain-in-a-prefab) |
| [6.5 · Tile Collision & One-Way Surfaces]({{ '/tiles-and-terrain/tile-collision-none-cell-and-from-source/' | relative_url }}) | [Choose tile collision geometry]({{ '/tiles-and-terrain/tile-collision-none-cell-and-from-source/' | relative_url }}#choose-tile-collision-geometry) · [Build solid and one-way platforms]({{ '/tiles-and-terrain/tile-collision-none-cell-and-from-source/' | relative_url }}#build-solid-and-one-way-platforms) |
