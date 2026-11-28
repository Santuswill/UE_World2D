---
title: "Building a Multi-Layer Parallax Background"
chapter: 2
order: 6
section: "2.6"
permalink: /rendering-and-visuals/building-a-multi-layer-parallax-background/
---

Create a layer for each distance in <strong class="ue">Project Settings</strong>. Give the nearest background a larger horizontal <strong class="w2d">Parallax Factor</strong> than the distant layers. For a starting comparison, try 0.75 for nearby islands, 0.35 for distant islands and 0.1 for clouds. Use 1 for ordinary world motion.

Place one Tiled Texture on each layer and enable parallax on the camera. Move the camera sideways past a distinct point in the artwork. The near islands should cross the screen faster than the clouds. Keep platforms and their collision on the normal world layer so their visible and physical edges stay together.

<p class="illustration" id="fig-2.6-01" lang="zh-CN"><code class="figure-id">FIG-2.6-01</code> （建议配图：三层背景并排显示 Layer Name 与 Parallax Factor，附同一画面中的近、中、远景。）</p>
