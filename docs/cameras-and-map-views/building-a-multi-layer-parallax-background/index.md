---
title: "Building a Multi-Layer Parallax Background"
chapter: 4
order: 4
section: "4.4"
permalink: /rendering-and-visuals/building-a-multi-layer-parallax-background/
---
Keep the camera following the player from the previous lesson. In Project Settings → Plugins → World2D → Layers, add three background layers behind the world artwork in the active Layer Group. Give clouds a horizontal Parallax Factor of 0.1, distant islands 0.35 and near islands 0.75. Leave the normal world layer at 1.

Open <code class="name">PF_FirstScene</code>. Add one Tiled Texture on each of those layers and give each strip a recognizable feature. Enable Repeat X and leave Draw Size X at 0 for an unlimited horizontal strip. For tile size and clipping, see <a href="{{ '/rendering-and-visuals/tiled-textures-repetition-clipping-and-unlimited-axes/' | relative_url }}">3.5 · Tiled Textures: Repetition, Clipping &amp; Unlimited Axes</a>.

Enable parallax on the active World2D Camera and walk sideways past Wall. The near islands should travel across the screen faster than the clouds. As a comparison, set the three horizontal factors to 1: the strips should now move together. Keep Wall and its collider on the normal world layer.

<p class="illustration" id="fig-2.6-01" lang="zh-CN"><code class="figure-id">FIG-2.6-01</code> （建议配图：三层背景并排显示 Layer Name 与 Parallax Factor，附同一画面中的近、中、远景。）</p>
