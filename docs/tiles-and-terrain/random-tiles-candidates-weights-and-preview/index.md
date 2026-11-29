---
title: "Random Tiles & Terrain Rules"
chapter: 6
order: 4
section: "6.4"
permalink: /tiles-and-terrain/random-tiles-candidates-weights-and-preview/
---

Use weights to vary a brush stroke, or use a Terrain Set when the surrounding cells determine the tile.

<figure class="guide-figure guide-figure--screenshot" id="terrain-set-editor">
  <a href="{{ '/assets/images/tiles-and-terrain/terrain-set-editor.png' | relative_url }}" style="width: 100%;"><img src="{{ '/assets/images/tiles-and-terrain/terrain-set-editor.png' | relative_url }}" width="1920" height="1040" style="width: 100%; height: auto;" alt="Terrain Set editor showing color-coded tile neighbors in Match Corners and Sides mode."></a>
</figure>

<h2 id="weight-random-tile-candidates">Weight random tile candidates</h2>

Create a Random Tile in the palette and add its candidate tiles. Give the common tile a larger weight and an accent tile a smaller one. Weights describe relative chances. A 3-to-1 split favors the first candidate but does not promise a fixed pattern of four cells.

Look at the Random Tile preview, then paint a broad patch in the layer to judge the distribution. The cycling preview shows possible tiles. It does not mean a painted grass cell should keep changing its chosen picture during play.

<div id="fig-4.8-01"></div>

<h2 id="match-terrain-neighbors">Match terrain neighbors</h2>

A Terrain Set chooses a display tile by looking at nearby terrain. Assign each candidate its neighbor pattern, then paint a patch with an interior, an outside edge and a corner. Check those three locations before adding more variants.

Use Empty where the neighbor must be vacant. Use Any where a neighbor may be any terrain but must be present. For a named terrain, require that specific terrain. If an edge chooses the wrong picture, inspect the matched neighborhood and the set’s corner/side or dual-grid rules.

<div id="fig-4.9-01"></div>
