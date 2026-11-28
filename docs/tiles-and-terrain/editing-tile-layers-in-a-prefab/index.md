---
title: "Editing Tile Layers in a Prefab"
chapter: 6
order: 7
section: "6.7"
permalink: /tiles-and-terrain/editing-tile-layers-in-a-prefab/
---

Open <code class="name">PF_FirstScene</code> and select the Tile Layer you added beside Floor. For the first strokes, leave the edge of the blue floor visible as a ruler.

In the <strong class="w2d">Prefab</strong> Outliner, select the <strong class="w2d">Tile Layer</strong> you want to paint. Choose a palette entry and stamp several cells. Switch to the erase tool to remove an unwanted placement. Zoom in on an edge to check that the brush follows the intended grid.

Keep ground and decoration in separate layers if they use different draw order or collision. Select the ground layer before fixing a missing floor cell. An identical image painted on the decoration layer can look correct while the player still falls through.

<p class="illustration" id="fig-4.7-01" lang="zh-CN"><code class="figure-id">FIG-4.7-01</code> （建议配图：Prefab 中选中地面 Tile Layer，显示 Palette 当前笔刷、网格和落笔位置。）</p>
