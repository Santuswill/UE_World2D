---
title: "Parallax Backgrounds"
chapter: 4
order: 3
section: "4.3"
permalink: /rendering-and-visuals/building-a-multi-layer-parallax-background/
---

Set a motion factor on each background layer and enable parallax on the camera displaying those layers.

<h2 id="build-a-scrolling-background">Build a scrolling background</h2>

In <strong class="ue">Project Settings</strong> → <strong class="ue">Plugins</strong> → <strong class="w2d">World2D</strong> → <strong class="w2d">Layers</strong>, place background layers before the gameplay layer in the active <strong class="w2d">Layer Group</strong>. Set a horizontal <strong class="w2d">Parallax Factor</strong> of `0.1` for clouds, `0.35` for distant islands and `0.75` for near islands. Keep the gameplay layer at `1`.

Assign a TiledTexture object to each background layer, enable <strong class="w2d">Repeat X</strong>, and set <strong class="w2d">Draw Size X</strong> to `0` for an unlimited strip. Enable parallax on the active World2D Camera and move sideways. The near islands should cross the frame faster than the clouds. Keep collidable scenery on the gameplay layer. See [repeat and clipping settings]({{ '/rendering-and-visuals/tiled-textures-repetition-clipping-and-unlimited-axes/' | relative_url }}#repeat-and-clip-a-texture).

<p class="illustration" id="fig-2.6-01" lang="zh-CN"><code class="figure-id">FIG-2.6-01</code> （建议配图：三层背景并排显示 Layer Name 与 Parallax Factor，附同一画面中的近、中、远景。）</p>
