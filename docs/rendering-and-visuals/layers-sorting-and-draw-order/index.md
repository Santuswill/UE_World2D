---
title: "Layer Sorting & Local Occlusion"
chapter: 3
order: 3
section: "3.3"
permalink: /rendering-and-visuals/layers-sorting-and-draw-order/
---

Use layer sorting to decide which whole object draws in front. Use local occlusion when a single picture contains both foreground and background details, such as a roof that should cover a character while the yard stays visible.

## Layer sorting

1. Open <strong class="ue">Edit</strong> → <strong class="ue">Project Settings</strong> → <strong class="ue">Plugins</strong> → <strong class="w2d">World2D</strong> → <strong class="w2d">Layers</strong>. Expand the <strong class="w2d">Layer Group</strong> and order its layers from back to front. Later entries draw over earlier entries.
2. Select the Actor’s <strong class="w2d">World2D Component</strong> → <strong class="ue">Details</strong> → <strong class="w2d">World2DCommon</strong> and assign <strong class="w2d">Layer Group</strong> and <strong class="w2d">Layer Name</strong>. For a Prefab object, choose the group in <strong class="w2d">Prefab Settings</strong> and assign the object’s <strong class="w2d">Sorting</strong> → <strong class="w2d">Layer Name</strong>.
3. In the project’s layer definition, choose <strong class="w2d">Sort Mode</strong>. Use <strong class="w2d">Manual</strong> for a fixed stack and assign each object an <strong class="w2d">Order In Layer</strong>. Higher values draw in front. Use <strong class="w2d">Along Axis</strong> when objects should swap order as they move. Higher pivot positions projected onto <strong class="w2d">Sort Axis</strong> draw in front.

For a top-down XY scene, try a sort axis of `(0, -1, 0)` and place each character’s pivot at its feet. Move one character past the other along Y. Their order should switch as their feet cross.

<p class="illustration" id="fig-2.4-01" lang="zh-CN"><code class="figure-id">FIG-2.4-01</code> （建议配图：展开同一 Layer Group，显示两个 Layer 的顺序以及 World 层的排序轴。）</p>

## Local occlusion

1. In the <strong class="w2d">Prefab Editor</strong>, select the background <strong class="w2d">Image</strong> in the Outliner. Right-click it, choose <strong class="w2d">New Object</strong> → <strong class="w2d">ImageOcclusionRegion</strong>, then use <strong class="w2d">Edit Image Mask</strong> to paint only the part that should cover the character.
2. On the region, set <strong class="w2d">Line Start</strong> and <strong class="w2d">Line End</strong> across the ground boundary where the character passes behind the scenery. The painted mask limits which pixels can cover the character. The depth line decides when that coverage takes effect.
3. On the character’s World2D component, enable <strong class="w2d">Receive Image Occlusion</strong>. Use matching layer and occlusion groups for the background and receiver. Adjust <strong class="w2d">Image Occlusion Reference Offset</strong> if the depth test should use the character’s feet instead of its visual pivot.
4. Move the character across the depth line and past the edge of the mask. To keep its covered pixels faintly visible, enable <strong class="w2d">Show When Occluded</strong> and set <strong class="w2d">Occluded Opacity</strong>, for example to `0.35`.

For ordinary foreground artwork that should contribute to the silhouette effect, enable <strong class="w2d">Occludes World2D</strong> on that foreground component. Disable it on decorative attachments that should never cover other parts of the character.

<p class="illustration" id="fig-2.7-01" lang="zh-CN"><code class="figure-id">FIG-2.7-01</code> （建议配图：在一张房屋图片上显示屋顶遮挡掩膜和角色走到屋顶后方的效果。）</p>
