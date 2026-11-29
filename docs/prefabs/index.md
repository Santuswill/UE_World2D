---
title: "Prefabs"
chapter: 2
order: 0
permalink: /prefabs/
---

A <strong class="w2d">Prefab</strong> stores a reusable 2D layout. In the Prefab Editor you place artwork, Actors, routes and trigger areas, then connect their behavior in a Blueprint graph. Each placement gets its own runtime instance, so two rooms can share a layout and track different doors, pickups and checkpoints.

<h2 id="where-to-edit-and-preview">Where to edit and preview a 2D scene</h2>

**Use the Prefab Editor as your main 2D workspace.** World2D draws its artwork through a dedicated 2D render pass. In Unreal’s Level Editor, you can position a Prefab placement, but the ordinary level viewport does not show its World2D artwork.

Double-click the Prefab asset in the **Content Browser** and open **Designer** to see the layout, arrange objects and adjust their layers. To check what the player will see, start **Play in Editor** with a **World2D Camera** set to the same plane as the Prefab. [4.1 · Activate a World2D Camera]({{ '/cameras-and-map-views/world2d-cameras-view-targets-and-projection-planes/' | relative_url }}#activate-a-camera)

<figure class="guide-figure guide-figure--screenshot" id="prefab-editor-overview">
  <a href="{{ '/assets/images/prefabs/prefab-editor-overview.png' | relative_url }}" style="width: 100%;"><img src="{{ '/assets/images/prefabs/prefab-editor-overview.png' | relative_url }}" width="1920" height="1080" style="width: 100%; height: auto;" alt="The Prefab Editor showing the PF_Platformer level with the New Object menu open in the World2D Outliner."></a>
</figure>

## Feature index

| Section | Jump to a task |
| --- | --- |
| [2.1 · Prefab Assets & Instances]({{ '/prefabs/prefab-assets-placements-and-runtime-instances/' | relative_url }}) | [Create a shared layout]({{ '/prefabs/prefab-assets-placements-and-runtime-instances/' | relative_url }}#create-a-shared-layout) · [Spawn a room from Blueprint]({{ '/prefabs/prefab-assets-placements-and-runtime-instances/' | relative_url }}#spawn-and-keep-the-instance) |
| [2.2 · Prefab Editor & Viewport]({{ '/prefabs/the-prefab-editor-viewport-outliner-details-and-graph/' | relative_url }}) | [Measure, duplicate or drop an object]({{ '/prefabs/the-prefab-editor-viewport-outliner-details-and-graph/' | relative_url }}#viewport-shortcuts) · [Control visibility]({{ '/prefabs/the-prefab-editor-viewport-outliner-details-and-graph/' | relative_url }}#set-visibility-and-participation) · [Inspect collision and picking]({{ '/prefabs/the-prefab-editor-viewport-outliner-details-and-graph/' | relative_url }}#inspect-the-shape-you-care-about) |
| [2.3 · Prefab Object Types & Hierarchy]({{ '/prefabs/choosing-a-prefab-object-type/' | relative_url }}) | [Choose a New Object type]({{ '/prefabs/choosing-a-prefab-object-type/' | relative_url }}#new-object-menu) · [Parent an object]({{ '/prefabs/choosing-a-prefab-object-type/' | relative_url }}#attach-to-a-parent) · [Attach to a socket]({{ '/prefabs/choosing-a-prefab-object-type/' | relative_url }}#attach-to-a-socket) |
| [2.4 · Parameter Overrides & Nested Prefabs]({{ '/prefabs/public-parameters-and-per-instance-overrides/' | relative_url }}) | [Expose a parameter]({{ '/prefabs/public-parameters-and-per-instance-overrides/' | relative_url }}#expose-a-field-on-the-source-prefab) · [Set a value in Blueprint]({{ '/prefabs/public-parameters-and-per-instance-overrides/' | relative_url }}#set-a-parameter-in-blueprint) · [Place a nested Prefab]({{ '/prefabs/public-parameters-and-per-instance-overrides/' | relative_url }}#place-a-child-layout) |
| [2.5 · Object References, Data & Events]({{ '/prefabs/object-references-ids-and-metadata/' | relative_url }}) | [Look up object data]({{ '/prefabs/object-references-ids-and-metadata/' | relative_url }}#use-the-reference-in-blueprint) · [Handle one trigger]({{ '/prefabs/object-references-ids-and-metadata/' | relative_url }}#handle-one-exit-area) · [Listen across the room]({{ '/prefabs/object-references-ids-and-metadata/' | relative_url }}#listen-to-every-area-in-a-room) |
| [2.6 · Object Loading, Removal & Restoration]({{ '/prefabs/object-loading-removal-and-restoration/' | relative_url }}) | [Inspect or restore a missing object]({{ '/prefabs/object-loading-removal-and-restoration/' | relative_url }}#restore-or-inspect-a-missing-object) |
| [2.7 · Instance State & Checkpoints]({{ '/prefabs/saving-instance-state-and-building-checkpoints/' | relative_url }}) | [Capture a checkpoint]({{ '/prefabs/saving-instance-state-and-building-checkpoints/' | relative_url }}#capture-a-checkpoint) · [Restore a room]({{ '/prefabs/saving-instance-state-and-building-checkpoints/' | relative_url }}#restore-the-room) |
