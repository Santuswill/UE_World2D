---
title: "World2D Component & Visual Sources"
chapter: 3
order: 1
section: "3.1"
permalink: /rendering-and-visuals/the-world2d-component-and-its-visual-sources/
---

In an Actor Blueprint, open <strong class="ue">Components</strong> → <strong class="ue">Add</strong> and choose <strong class="w2d">World2D Component</strong>. Select the component, open <strong class="ue">Details</strong> → <strong class="w2d">Source</strong> and set <strong class="w2d">Animation Mode</strong> to <strong class="w2d">Direct</strong>. The <strong class="w2d">Source Type</strong> menu selects what the component displays.

## Source Type menu

| Source Type | Use it for | How to use it |
| --- | --- | --- |
| `Image` | A single texture or a solid-color rectangle | Assign <strong class="w2d">Texture</strong>. Under <strong class="w2d">World2DCommon</strong>, set <strong class="w2d">Draw Size</strong> and <strong class="w2d">Tint</strong>. Leave Texture empty to draw a rectangle. |
| `Tiled Texture` | A repeating floor, backdrop or horizontal strip | Assign <strong class="w2d">Texture</strong>. In <strong class="w2d">Tiling</strong>, set <strong class="w2d">Tile World Size</strong> for one repeat and <strong class="w2d">Draw Size</strong> for the whole strip. [Repeat and clip a texture]({{ '/rendering-and-visuals/tiled-textures-repetition-clipping-and-unlimited-axes/' | relative_url }}). |
| `Sprite` | Reusable artwork with its own crop, pivot and sockets | Assign a World2D <strong class="w2d">Sprite</strong>. Edit the Sprite asset to change the picture or pivot for all components using it. [Crop an atlas frame](#crop-a-sprite-from-a-texture-atlas). |
| `Sequence` | A frame animation | Assign <strong class="w2d">Sequence</strong>. Enable <strong class="w2d">Auto Play Sequence</strong> to start on initialization and <strong class="w2d">Loop Sequence</strong> for continuous playback. Adjust <strong class="w2d">Sequence Play Rate</strong> for this instance. |
| `Prefab` | A reusable arrangement that follows the component | Assign <strong class="w2d">Prefab</strong> and set any <strong class="w2d">Prefab Parameter Overrides</strong>. The child Prefab’s pivot follows the component. In Blueprint, <strong class="w2d">Get Prefab Instance</strong> returns that child. [Public parameters]({{ '/prefabs/public-parameters-and-per-instance-overrides/' | relative_url }}). |
| `Widget` | A UMG panel drawn in the 2D scene | Set <strong class="w2d">Widget Class</strong> to a User Widget Blueprint and set <strong class="w2d">Draw Size</strong> for its layout. Enable <strong class="w2d">Widget Interaction</strong> for pointer input. [Scene widget setup]({{ '/rendering-and-visuals/world2d-widgets-and-screen-space-ui/' | relative_url }}#place-a-widget-in-the-scene). |
| `Directional Animation` | Artwork that changes with a character’s facing | Assign <strong class="w2d">Directional Animation</strong> and set <strong class="w2d">Direct Animation Direction</strong> in degrees, or drive direction from movement. The asset supplies the Sprite or Sequence for each facing. [Configure directional playback]({{ '/animation/sprite-and-sequence/direct-playback-and-directional-animation/' | relative_url }}). |

For a quick visibility check, choose <strong class="w2d">Image</strong>, leave <strong class="w2d">Texture</strong> empty and set <strong class="w2d">Draw Size</strong> to `64 × 32` with a bright <strong class="w2d">Tint</strong>. A colored rectangle should appear when the Actor is in view.

<p class="illustration" id="fig-2.1-01" lang="zh-CN"><code class="figure-id">FIG-2.1-01</code> （建议配图：选中 Actor 的 World2D Component，在右侧标出 Animation Mode、Source Type 和 Draw Size。）</p>

## Crop a Sprite from a texture atlas

1. In the <strong class="ue">Content Browser</strong>, create a <strong class="w2d">World2D Sprite</strong> and open it. Set <strong class="w2d">Texture Type</strong> to <strong class="w2d">Texture Atlas</strong> and assign the atlas to <strong class="w2d">Texture</strong>.
2. Set <strong class="w2d">Atlas Origin</strong> to the frame’s top-left pixel. Set <strong class="w2d">Atlas Size</strong> to its width and height in pixels. If a neighboring frame appears along one edge, adjust this rectangle.
3. Set the Sprite’s <strong class="w2d">Draw Size</strong> and <strong class="w2d">Pivot</strong>, then save. On the Actor’s World2D component, select <strong class="w2d">Sprite</strong> as the source and assign the saved asset.

<p class="illustration" id="fig-2.2-01" lang="zh-CN"><code class="figure-id">FIG-2.2-01</code> （建议配图：在 Sprite 编辑器里选中同一图集的一块，标出 Atlas Origin、Atlas Size 和 Draw Size。）</p>
