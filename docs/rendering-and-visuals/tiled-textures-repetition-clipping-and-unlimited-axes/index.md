---
title: "Tiled Textures & Clipping"
chapter: 3
order: 4
section: "3.4"
permalink: /rendering-and-visuals/tiled-textures-repetition-clipping-and-unlimited-axes/
---

Use a <strong class="w2d">Tiled Texture</strong> to repeat one image across a background or floor. On a World2D component, set <strong class="ue">Details</strong> → <strong class="w2d">Source</strong> → <strong class="w2d">Animation Mode</strong> to <strong class="w2d">Direct</strong>, set <strong class="w2d">Source Type</strong> to <strong class="w2d">Tiled Texture</strong>, and assign <strong class="w2d">Texture</strong>. In a Prefab, add a <strong class="w2d">TiledTexture</strong> object and select it in the Outliner.

## Repeat and clip a texture

| Setting in Tiling | What it controls |
| --- | --- |
| <strong class="w2d">Tile World Size</strong> | World-space width and height of one texture repeat. Increase the width to spread each copy over more ground. |
| <strong class="w2d">Repeat X</strong>, <strong class="w2d">Repeat Y</strong> | Enable repetition separately along the horizontal and vertical texture axes. |
| <strong class="w2d">Draw Size</strong> | Width and height of the clipping rectangle. A zero value on one axis leaves the clip unlimited on that axis. |
| <strong class="w2d">Draw Pivot</strong>, <strong class="w2d">Texture Pivot</strong>, <strong class="w2d">UV Offset</strong> | Draw Pivot anchors the finite clip. Texture Pivot and UV Offset align the pattern inside it. |

For a horizontal mountain strip, enable <strong class="w2d">Repeat X</strong>, clear <strong class="w2d">Repeat Y</strong>, and set <strong class="w2d">Draw Size X</strong> to `0`. To make a finite strip showing three copies, use a tile width of `100` and a clip width of `300`. Widening the clip reveals more of the pattern at the same density.

<figure class="guide-figure">
  <a href="{{ '/assets/images/concepts/repeat-and-clip.png' | relative_url }}"><img src="{{ '/assets/images/concepts/repeat-and-clip.png' | relative_url }}" alt="Two clips contain two and three copies of the same pattern. One repeat stays 100 world units wide." width="596" height="190" loading="lazy"></a>
  <figcaption>Increasing the clip width reveals more copies at the same scale.</figcaption>
</figure>

For several strips moving at different speeds with the camera, see [4.4 · Building a Multi-Layer Parallax Background]({{ '/rendering-and-visuals/building-a-multi-layer-parallax-background/' | relative_url }}).
