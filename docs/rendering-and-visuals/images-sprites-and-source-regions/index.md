---
title: "Images, Sprites & Source Regions"
chapter: 3
order: 2
section: "3.2"
permalink: /rendering-and-visuals/images-sprites-and-source-regions/
---

Use an Image for artwork that only needs to be drawn once. A Sprite is useful when several Actors need the same cropped image, pivot, sockets or shape. Create a World2D Sprite from the <strong class="ue">Content Browser</strong>, open it, and choose the source texture.

For an atlas, set the source rectangle to one item. Atlas Origin identifies where to start reading pixels. Atlas Size identifies how many pixels belong to the item. <strong class="w2d">Draw Size</strong> sets how large that piece looks in the scene. If the frame includes a strip of its neighbor, fix the source rectangle before changing Draw Size.

<p class="illustration" id="fig-2.2-01" lang="zh-CN"><code class="figure-id">FIG-2.2-01</code> （建议配图：在 Sprite 编辑器里选中同一图集的一块，标出 Atlas Origin、Atlas Size 和 Draw Size。）</p>
