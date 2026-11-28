---
title: "The World2D Component & Its Visual Sources"
chapter: 3
order: 1
section: "3.1"
permalink: /rendering-and-visuals/the-world2d-component-and-its-visual-sources/
---

Add a <strong class="w2d">World2D Component</strong> to an <strong class="ue">Actor</strong> that already owns the gameplay logic. In <strong class="ue">Details</strong>, choose <code>Direct</code> under Animation Mode. Source Type then tells the component what to draw. Pick <code>Image</code> for a texture or a colored rectangle, <code>Sprite</code> for saved artwork with its own settings, or <code>Sequence</code> for frame animation.

Start with Image, leave Texture empty, set <strong class="w2d">Draw Size</strong> to 64 by 32 and pick a bright <strong class="w2d">Tint</strong>. Play the level. If you see the rectangle, the component, layer and camera already work. Assign your artwork next. This makes a missing texture easier to diagnose.

<p class="illustration" id="fig-2.1-01" lang="zh-CN"><code class="figure-id">FIG-2.1-01</code> （建议配图：选中 Actor 的 World2D Component，在右侧标出 Animation Mode、Source Type 和 Draw Size。）</p>
