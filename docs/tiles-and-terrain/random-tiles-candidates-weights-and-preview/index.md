---
title: "Random Tiles & Terrain Rules"
chapter: 6
order: 4
section: "6.4"
permalink: /tiles-and-terrain/random-tiles-candidates-weights-and-preview/
---

Use weights to vary a brush stroke, or use a Terrain Set when the surrounding cells determine the tile.

<h2 id="weight-random-tile-candidates">Weight random tile candidates</h2>

Create a Random Tile in the palette and add its candidate tiles. Give the common tile a larger weight and an accent tile a smaller one. Weights describe relative chances. A 3-to-1 split favors the first candidate but does not promise a fixed pattern of four cells.

Look at the Random Tile preview, then paint a broad patch in the layer to judge the distribution. The cycling preview shows possible tiles. It does not mean a painted grass cell should keep changing its chosen picture during play.

<p class="illustration" id="fig-4.8-01" lang="zh-CN"><code class="figure-id">FIG-4.8-01</code> （建议配图：展开一个 Random Tile 的候选项和权重，旁边显示实际铺出的一片地面。）</p>

<h2 id="match-terrain-neighbors">Match terrain neighbors</h2>

A Terrain Set chooses a display tile by looking at nearby terrain. Assign each candidate its neighbor pattern, then paint a patch with an interior, an outside edge and a corner. Check those three locations before adding more variants.

Use Empty where the neighbor must be vacant. Use Any where a neighbor may be any terrain but must be present. For a named terrain, require that specific terrain. If an edge chooses the wrong picture, inspect the matched neighborhood and the set’s corner/side or dual-grid rules.

<p class="illustration" id="fig-4.9-01" lang="zh-CN"><code class="figure-id">FIG-4.9-01</code> （建议配图：显示一条边缘规则及其匹配邻格，标出 Empty、Any 和指定 Terrain 的区别。）</p>
