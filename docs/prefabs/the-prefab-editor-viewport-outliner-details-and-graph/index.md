---
title: "The Prefab Editor: Viewport, Outliner, Details & Graph"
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

<p class="illustration" id="fig-3.2-01" lang="zh-CN"><code class="figure-id">FIG-3.2-01</code> （建议配图：同一 Prefab 选中 Door 时的 Outliner、视口和 Details，标出 Graph 和 Prefab Settings 的入口。）</p>
