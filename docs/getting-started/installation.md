---
title: Installation and Project Setup
chapter: 1
order: 1
permalink: /getting-started/installation/
---

These steps are for Unreal Engine 5.8.

## Install World2D

<aside class="callout important" markdown="1">
<span class="label">Important</span>

If you are installing the source ZIP, install the Unreal C++ toolchain before opening the project. Unreal uses it to compile the plugin.

</aside>

1. Close the editor. Open the folder that contains your `.uproject` file.
2. Copy the `World2D` folder into `Plugins`. If your project has no `Plugins` folder, create one. The file should now be at `YourProject/Plugins/World2D/World2D.uplugin`.
3. Double-click the `.uproject` file. If Unreal asks to rebuild the plugin, click <strong class="ue">Yes</strong>.
4. In <strong class="ue">Edit → Plugins</strong>, check that <strong class="w2d">World2D</strong> is enabled. Restart if prompted.

<aside class="callout tip" markdown="1">
<span class="label">Tip</span>

Right-click an empty spot in the <strong class="ue">Content Browser</strong>. If <strong class="w2d">World2D</strong> appears in the asset menu, the editor has loaded the plugin.

</aside>

<!-- （建议配图：左图展开工程目录，在同一层看到 .uproject 和 Plugins，并展开到 World2D.uplugin；右图圈出内容浏览器空白处右键菜单中的 World2D。） -->
<figure class="guide-figure">
  <a href="{{ '/assets/images/getting-started/install-world2d.png' | relative_url }}"><img src="{{ '/assets/images/getting-started/install-world2d.png' | relative_url }}" alt="Project folder tree ending in Plugins/World2D/World2D.uplugin, next to the World2D entry in the Content Browser menu." width="810" height="241" loading="lazy"></a>
  <figcaption>Place World2D inside the Plugins folder, then look for World2D in the asset menu.</figcaption>
</figure>

## Which plugins does World2D use?

Unreal enables three plugins with World2D.

- <strong class="ue">Procedural Mesh Component</strong> gives World2D components the mesh they draw at runtime.
- <strong class="ue">Data Validation</strong> lets the editor check World2D assets for setup errors.
- <strong class="ue">Toolset Registry</strong> makes World2D’s editor tools available through MCP.

<strong class="ue">Instanced Struct</strong> (`FInstancedStruct`) lets each Prefab object store its own kind of <strong class="w2d">Data</strong>. For example, a pickup can store an item name and a quantity. UE 5.8 includes the type and its editor picker, so you can leave the legacy <strong class="ue">Struct Utils</strong> plugin off.

## Find the project settings

Open <strong class="ue">Edit</strong> → <strong class="ue">Project Settings</strong>, then select <strong class="ue">Plugins</strong> → <strong class="w2d">World2D</strong>. The defaults work for your first scene.

- <strong class="w2d">Layers</strong> — Choose what draws in front and how each layer scrolls as the camera moves. Expand <strong class="w2d">Layer Groups</strong> and open <code class="name">Default</code>. The first scene uses two layers in this group: <code class="name">Background</code> and <code class="name">World</code>.
- <strong class="w2d">Lighting</strong> — Set the default lighting for a scene and the maximum lighting resolution for games and previews.
- <strong class="w2d">Highlight</strong> — Choose the outline styles objects can use when highlighted.
- <strong class="w2d">Collision</strong> — Set the grid cell size World2D uses to find nearby collision shapes.
- <strong class="w2d">Picking</strong> — Set the grid cell size World2D uses to find selectable objects under the pointer.
- <strong class="w2d">Map View</strong> — Set up map presets and the grid used to find objects in a map view.
- <strong class="w2d">Instances</strong> — Choose when managed objects load or unload and how much of that work can happen per frame.
- <strong class="w2d">Tile Editor</strong> — Change the spacing, color, and thickness of the tile editor’s grid lines.
- <strong class="w2d">Fallback</strong> — Choose the axis World2D sorts objects along when their layer name has no sorting rule.

<!-- （建议配图：左侧选中 Plugins → World2D，右侧保留九个分类标题；只展开 Layers → Layer Groups → Default，标出下一节会用到的 Background 和 World。） -->
<figure class="guide-figure">
  <a href="{{ '/assets/images/getting-started/project-layers.png' | relative_url }}"><img src="{{ '/assets/images/getting-started/project-layers.png' | relative_url }}" alt="World2D Project Settings categories and the Default layer group with Background and World highlighted." width="843" height="399" loading="lazy"></a>
  <figcaption>In Project Settings, open Plugins → World2D → Layers. Expand the Default group to find Background and World.</figcaption>
</figure>
