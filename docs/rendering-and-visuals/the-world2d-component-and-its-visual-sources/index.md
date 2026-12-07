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
| `Image` | A UI material, texture or solid-color rectangle | Set **UI Material** or **Texture**, then adjust **Draw Size**, **Pivot** and **Tint**. |
| `Tiled Texture` | A repeating floor, backdrop or horizontal strip | Assign <strong class="w2d">Texture</strong>. In <strong class="w2d">Tiling</strong>, set <strong class="w2d">Tile World Size</strong> for one repeat and <strong class="w2d">Draw Size</strong> for the whole strip. [Repeat and clip a texture]({{ '/rendering-and-visuals/tiled-textures-repetition-clipping-and-unlimited-axes/' | relative_url }}). |
| `Sprite` | Reusable artwork with its own crop, pivot and sockets | Assign a World2D <strong class="w2d">Sprite</strong>. Edit the Sprite asset to change the picture or pivot for all components using it. [Create and configure a World2D Sprite]({{ '/rendering-and-visuals/images-sprites-and-source-regions/' | relative_url }}). |
| `Sequence` | A frame animation | Assign <strong class="w2d">Sequence</strong>. Enable <strong class="w2d">Auto Play Sequence</strong> to start on initialization and <strong class="w2d">Loop Sequence</strong> for continuous playback. Adjust <strong class="w2d">Sequence Play Rate</strong> for this instance. |
| `Prefab` | A reusable arrangement that follows the component | Assign <strong class="w2d">Prefab</strong> and set any <strong class="w2d">Prefab Parameter Overrides</strong>. The child Prefab’s pivot follows the component. In Blueprint, <strong class="w2d">Get Prefab Instance</strong> returns that child. [Public parameters]({{ '/prefabs/public-parameters-and-per-instance-overrides/' | relative_url }}). |
| `Widget` | A UMG panel drawn in the 2D scene | Set <strong class="w2d">Widget Class</strong> to a User Widget Blueprint and set <strong class="w2d">Draw Size</strong> for its layout. Enable <strong class="w2d">Widget Interaction</strong> for pointer input. [Scene widget setup]({{ '/rendering-and-visuals/world2d-widgets-and-screen-space-ui/' | relative_url }}#place-a-widget-in-the-scene). |
| `Directional Animation` | Artwork that changes with a character’s facing | Assign <strong class="w2d">Directional Animation</strong> and set <strong class="w2d">Direct Animation Direction</strong> in degrees, or drive direction from movement. The asset supplies the Sprite or Sequence for each facing. [Configure directional playback]({{ '/animation/sprite-and-sequence/' | relative_url }}#play-a-sequence-or-directional-animation). |

For a quick visibility check, choose <strong class="w2d">Image</strong>, leave **UI Material** and **Texture** empty and set <strong class="w2d">Draw Size</strong> to `64 × 32` with a bright <strong class="w2d">Tint</strong>. A colored rectangle should appear when the Actor is in view.

<h2 id="draw-an-image-with-a-ui-material">Draw an Image with a UI material</h2>

1. In the Material Editor, set **Material Domain** to **User Interface**. For a translucent image, choose **Translucent** and connect the color to **Final Color** and the alpha to **Opacity**. To use the component’s **Tint**, multiply your color and alpha by the corresponding **Vertex Color** channels.
2. On a World2D Component, choose **Direct** → **Image** and assign the material or material instance to **UI Material**. You can also set **UI Material** on an Image in the Prefab Editor. Both use the Image’s size and pivot. Clearing the material reveals the assigned texture. Clearing both draws a tinted rectangle.
3. To change one Image during play, call **Get or Create Dynamic UI Material** on that component. Use **Set Scalar Parameter Value** or **Set Vector Parameter Value** on the returned instance. For example, expose a scalar named `Fill` in a progress-bar material and set it to `0.5` to show half the bar. After calling **Set UI Material** to replace the material, get the dynamic instance again.

World2D’s texture-based lighting, flash and image occlusion operate on the texture rendering path. Implement any of those effects you need in the UI material when it supplies the Image.

<div id="fig-2.1-01"></div>

<span id="crop-a-sprite-from-a-texture-atlas"></span>
<span id="fig-2.2-01"></span>

For the atlas picker and pixel coordinates, see [3.2 · Create a Sprite from a texture or atlas]({{ '/rendering-and-visuals/images-sprites-and-source-regions/' | relative_url }}#crop-a-sprite-from-a-texture-atlas).
