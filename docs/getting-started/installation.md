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

<figure class="guide-figure guide-figure--screenshot" id="fig-1.1-01">
  <a href="{{ '/assets/images/getting-started/fig-1.1-01.png' | relative_url }}" style="width: calc(min(100%, 686px) * 2 / 3);" aria-label="View the World2D asset menu at full size"><img src="{{ '/assets/images/getting-started/fig-1.1-01.png' | relative_url }}" width="686" height="483" alt="The Content Browser menu with World2D selected and asset types such as World2D Prefab and World2D Sequence listed on the right."></a>
  <figcaption><code class="figure-id">FIG-1.1-01</code> World2D in the Content Browser asset menu.</figcaption>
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

<figure class="guide-figure guide-figure--screenshot" id="fig-1.1-02">
  <a href="{{ '/assets/images/getting-started/fig-1.1-02.png' | relative_url }}" style="width: 100%;" aria-label="View the World2D project settings at full size"><img src="{{ '/assets/images/getting-started/fig-1.1-02.png' | relative_url }}" width="1920" height="1039" style="width: 100%; height: auto;" alt="Unreal Engine Project Settings with World2D selected and the Default layer group expanded to show its layers, including Background and World."></a>
  <figcaption><code class="figure-id">FIG-1.1-02</code> The Default layer group in World2D project settings.</figcaption>
</figure>
