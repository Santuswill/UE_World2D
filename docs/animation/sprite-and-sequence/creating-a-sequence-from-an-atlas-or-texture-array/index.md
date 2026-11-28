---
title: "Creating a Sequence from an Atlas or Texture Array"
chapter: 8
order: 3
section: "8.2.1"
permalink: /animation/sprite-and-sequence/creating-a-sequence-from-an-atlas-or-texture-array/
---

Create a World2D Sequence in the <strong class="ue">Content Browser</strong>. For a regular atlas, select the grid texture source and enter Columns and Rows. Divide the texture width by the column count and the height by the row count to check a frame’s dimensions. A 512 × 256 sheet with four columns and two rows has eight 128 × 128 cells.

For separate images, choose the texture-list source and add them in playback order. Scrub the first, middle and last frames. Check that each crop contains one complete pose and that the feet or center stay in the same place.

<p class="illustration" id="fig-8.2.1-01" lang="zh-CN"><code class="figure-id">FIG-8.2.1-01</code> （建议配图：Sequence 编辑器显示一张规则图集、行列数和当前选中的帧。）</p>
