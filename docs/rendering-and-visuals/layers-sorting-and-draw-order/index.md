---
title: "Layers, Sorting & Draw Order"
chapter: 3
order: 4
section: "3.4"
permalink: /rendering-and-visuals/layers-sorting-and-draw-order/
---

Open <strong class="ue">Project Settings</strong> and find Plugins → World2D → Layers. Choose a <strong class="w2d">Layer Group</strong> and put the layers in draw order. Later entries draw in front of earlier entries. Put distant sky in a background layer and characters in the world layer.

Inside one layer, use Manual sorting and Order In Layer when one item must always draw over another. For top-down characters walking past one another, choose positional sorting and set the sort axis. Give both characters a foot pivot. Walk one past the other and check that the overlap changes at their feet.

<p class="illustration" id="fig-2.4-01" lang="zh-CN"><code class="figure-id">FIG-2.4-01</code> （建议配图：展开同一 Layer Group，显示两个 Layer 的顺序以及 World 层的排序轴。）</p>
