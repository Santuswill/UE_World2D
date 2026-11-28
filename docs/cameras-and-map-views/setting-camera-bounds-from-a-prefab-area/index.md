---
title: "Setting Camera Bounds from a Prefab Area"
chapter: 11
order: 4
section: "11.4"
permalink: /cameras-and-map-views/setting-camera-bounds-from-a-prefab-area/
---

Draw a finite rectangular <strong class="w2d">Shaped Area</strong> around the playable scene. On the <strong class="w2d">Prefab</strong> instance, resolve its Area reference and call Get Area Bounds 2D. Check the result before passing the minimum and maximum points to Set Camera Bounds on the active camera.

Move the player toward all four edges. The camera should respect the rectangle while the player continues to use normal movement. If a moved or scaled Prefab gives the wrong result, make sure the bounds come from the running instance in the camera’s plane.

<p class="illustration" id="fig-11.4-01" lang="zh-CN"><code class="figure-id">FIG-11.4-01</code> （建议配图：同一张组合图展示 Prefab 的边界矩形，以及 Get Area Bounds 2D 到 Set Camera Bounds 的接线。）</p>
