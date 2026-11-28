---
title: "Choosing a Prefab Object Type"
chapter: 2
order: 3
section: "2.3"
permalink: /prefabs/choosing-a-prefab-object-type/
---

Choose the type according to what the object should do. In the <strong class="w2d">Prefab Editor</strong>, right-click in the <strong class="w2d">World2D Outliner</strong>, open <strong class="w2d">New Object</strong>, then select a type. Select the new row to configure it in <strong class="ue">Details</strong>. The current parent affects which types you can add.

| What you need | Object to add | What to configure |
| --- | --- | --- |
| Static art or a frame animation | <strong class="w2d">Image</strong>, <strong class="w2d">Sprite</strong> or <strong class="w2d">Sequence</strong> | Assign the texture, Sprite or Sequence asset. An Image with an empty texture can draw a solid rectangle using <strong class="w2d">Draw Size</strong> and <strong class="w2d">Tint</strong>. |
| Repeating scenery or a painted map | <strong class="w2d">TiledTexture</strong> or <strong class="w2d">TileLayer</strong> | Use a repeating texture for a backdrop. For editable grid cells, select a Tile Layer and turn on <strong class="w2d">Tile Paint</strong>. |
| A character or interactive prop with Blueprint logic | <strong class="ue">Actor</strong> | Set <strong class="w2d">Actor Class</strong> and its instance-editable properties. |
| A destination, patrol path or trigger | <strong class="w2d">Point</strong>, <strong class="w2d">Route</strong>, <strong class="w2d">ShapeArea</strong> or <strong class="w2d">PaintedArea</strong> | Position a Point, edit the points on a Route, or define the Area’s shape. A guard can follow one Route with many waypoints. |
| A clickable or occluding part of an image | <strong class="w2d">ImageRegion</strong> or <strong class="w2d">ImageOcclusionRegion</strong> | Select the source Image first, add the region as its child, then edit the mask. |
| A local light | <strong class="w2d">Light</strong> | Place it in the scene, then set its color and range. |
| Multiple objects that move together | <strong class="w2d">Group</strong> or <strong class="w2d">Prefab</strong> | Use a Group for a shared transform. Set <strong class="w2d">Prefab Asset</strong> on a Prefab object to reuse a separately authored layout. |
| A repeated arrangement of objects | <strong class="w2d">Generator</strong> | Add candidate templates and their weights, inspect the layout preview, then click <strong class="w2d">Generate</strong> and save the asset. |

For an extension-provided object such as <strong class="w2d">Spine</strong>, see the [object type index]({{ '/reference/prefab-object-type-index/' | relative_url }}).
