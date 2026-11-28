---
title: "Prefab Editor & Viewport"
chapter: 2
order: 2
section: "2.2"
permalink: /prefabs/the-prefab-editor-viewport-outliner-details-and-graph/
---

Double-click a <strong class="w2d">World2D Prefab</strong> in the <strong class="ue">Content Browser</strong> to open its editor. Use <strong class="ue">Designer</strong> to edit the layout and <strong class="ue">Graph</strong> to define how this Prefab responds during play.

| Where | What you can do |
| --- | --- |
| <strong class="w2d">World2D Outliner</strong> | Find an object by label or hierarchy. Select its row to inspect it, or right-click for creation, attachment and event commands. |
| <strong class="w2d">Viewport</strong> | Position the selected object. Press <kbd>F</kbd> to center it, use the middle mouse button to pan, or turn on <strong class="w2d">Collision Shapes</strong> to inspect geometry. |
| <strong class="ue">Details</strong> | Edit the selected object. For an Image, change <strong class="w2d">Image</strong> → <strong class="w2d">Tint</strong> and watch its color update in the viewport. |
| <strong class="w2d">Prefab Settings</strong> in the top toolbar | Edit the whole asset. Choose <strong class="w2d">Prefab</strong> → <strong class="w2d">Plane</strong>, the sorting <strong class="w2d">Layer Group</strong>, or the grid settings here. Select an Outliner row to return to that object’s properties. |
| <strong class="ue">Graph</strong> at the top right | Open the Prefab’s Blueprint graph. Use <strong class="ue">Designer</strong> to return to the layout. |

To check which settings you are editing, select an Image and find its <strong class="w2d">Draw Size</strong> in <strong class="ue">Details</strong>. Click <strong class="w2d">Prefab Settings</strong> and the same panel now shows <strong class="w2d">Plane</strong>. [Figure 1.2-03]({{ '/getting-started/first-scene/' | relative_url }}#fig-1.2-03) shows this second view with the floor and wall still visible.

<figure class="guide-figure guide-figure--screenshot" id="fig-3.2-01">
  <a href="{{ '/assets/images/prefabs/fig-3.2-01.png' | relative_url }}?v=eefc5dd2" style="width: 100%;" aria-label="View the New Object menu at full size"><img src="{{ '/assets/images/prefabs/fig-3.2-01.png' | relative_url }}?v=eefc5dd2" width="1920" height="1039" style="width: 100%; height: auto;" alt="In the PF_Platformer Outliner, TiledTexture is selected and Image is highlighted in the New Object menu. The Details panel shows the selected background texture and its tiling settings."></a>
  <figcaption><code class="figure-id">FIG-3.2-01</code> Right-click in the World2D Outliner to open the New Object menu.</figcaption>
</figure>

## Viewport shortcuts

Use the <strong class="w2d">Prefab Editor</strong> viewport and <strong class="w2d">World2D Outliner</strong> to arrange objects and measure gaps in scene units. Select the object in the Outliner or viewport. Give the viewport keyboard focus before using its shortcuts.

| Task | Control | Result |
| --- | --- | --- |
| Center on the selection | <kbd>F</kbd> | Moves the view to the selection at the current zoom. |
| Fit the selection on screen | <kbd>Shift+F</kbd> | Centers the selection and adjusts zoom to fit its bounds. |
| Duplicate a placement | <kbd>Ctrl+D</kbd> | Creates a copy with a numbered label. Move the copy to its new position. |
| Check the gap between two edges | Hold <kbd>M</kbd>, then drag between the edges | Shows the line length and its horizontal and vertical spans. Hold <kbd>Shift</kbd> while dragging to constrain the measurement to one axis. |
| Place an object on a ledge | In a side-view Prefab, select the object above the ledge and press <kbd>End</kbd> | Drops the object onto eligible support below it. A visual without collision can use its draw bounds for the drop. |

For a platform placement, turn on <strong class="w2d">Collision Shapes</strong>, position the object above the intended support, then press <kbd>End</kbd>. Zoom in on the contact point to check which surface the object landed on.

<p class="illustration" id="fig-3.5-01" lang="zh-CN"><code class="figure-id">FIG-3.5-01</code> （建议配图：并排显示 M 测量一段平台和 End 落地后的接触点，保留视口坐标。）</p>

## Set visibility and participation

| Intent | Where to set it | Effect |
| --- | --- | --- |
| See behind a branch in Designer | <strong class="w2d">World2D Outliner</strong> → <strong class="w2d">eye icon</strong> beside the row | Hides that hierarchy from the editing view. Ordinary gameplay objects keep their runtime behavior. |
| Keep a scale guide or mock character in the editor | Right-click the Outliner row → <strong class="w2d">Preview Only</strong> | Excludes that branch from the game and Play In Editor. |
| Start a gate or another branch inactive | Select it → <strong class="ue">Details</strong> → <strong class="w2d">Object</strong> → <strong class="w2d">Enabled</strong> | Disabling a parent also disables participation for its descendants. To switch it during play, call <strong class="w2d">Set Referenced Prefab Object Enabled</strong> with the object reference. |

## Inspect the shape you care about

In the <strong class="ue">Designer</strong> viewport toolbar, open <strong class="w2d">Show</strong> → <strong class="w2d">Draw Bounds</strong> for the full drawing rectangle, including transparent pixels. Choose <strong class="w2d">Show</strong> → <strong class="w2d">Selection Region</strong> to see what the pointer can pick. Toggle <strong class="w2d">Collision Shapes</strong> directly on the toolbar to inspect physical geometry.

For example, if a transparent corner of a sprite blocks movement, enable <strong class="w2d">Collision Shapes</strong> and compare the collision outline with <strong class="w2d">Draw Bounds</strong>. If the problem occurs only when clicking the corner, inspect <strong class="w2d">Selection Region</strong> instead.
