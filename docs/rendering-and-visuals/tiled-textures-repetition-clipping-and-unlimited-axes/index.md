---
title: "Tiled Textures: Repetition, Clipping & Unlimited Axes"
chapter: 2
order: 5
section: "2.5"
permalink: /rendering-and-visuals/tiled-textures-repetition-clipping-and-unlimited-axes/
---

A Tiled Texture has two sizes. Tile World Size sets the width and height of one copy. <strong class="w2d">Draw Size</strong> clips the whole strip. For example, a tile width of 100 and a clip width of 300 can show three repeats when the edges line up.

For a horizontal mountain strip, enable Repeat X and turn off Repeat Y. Set Draw Size X to 0 for an unlimited horizontal clip. Keep a finite height if the strip needs a top and bottom edge. Adjust Texture Pivot or UV Offset to line up the pattern. Changing the clip width should reveal more artwork at the same density.

<figure class="guide-figure">
  <a href="{{ '/assets/images/concepts/repeat-and-clip.png' | relative_url }}"><img src="{{ '/assets/images/concepts/repeat-and-clip.png' | relative_url }}" alt="Two clips contain two and three copies of the same pattern. One repeat stays 100 world units wide." width="596" height="190" loading="lazy"></a>
  <figcaption>Increasing the clip width reveals more copies at the same scale.</figcaption>
</figure>
