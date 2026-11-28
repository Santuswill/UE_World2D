---
title: "Creating and Painting an Image Region"
chapter: 10
order: 3
section: "10.3"
permalink: /interaction-and-picking/creating-and-painting-an-image-region/
---

Select the parent Image in the <strong class="w2d">Prefab</strong>. Add an <strong class="w2d">Image Region</strong> under it and paint the part of the picture that should respond, such as the drawer handle. Give the region a recognizable interaction name. Paint enough area to click comfortably at the smallest expected view size.

Keep one region per independently clickable item. For a stack of tapes where each tape has its own description, paint separate regions and test the gaps. The region is tied to the image, so moving the parent keeps the hit area aligned.

<p class="illustration" id="fig-10.3-01" lang="zh-CN"><code class="figure-id">FIG-10.3-01</code> （建议配图：选中 Image 下的一个 Image Region，只显示该物件的绘制掩膜和 Interaction Name。）</p>
