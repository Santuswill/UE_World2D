---
title: World Planes and Coordinates
chapter: 1
order: 3
permalink: /getting-started/world-planes-and-coordinates/
---

## Choose a plane

Open <code class="name">PF_FirstScene</code>. Click <strong class="w2d">Prefab Settings</strong> in the toolbar. In the right-hand <strong class="ue">Details</strong> panel, open <strong class="w2d">Prefab → Plane</strong>. The plane determines which Unreal world axes point right and up on screen.

| Plane | Right on screen | Up on screen |
| --- | --- | --- |
| `Top XY` | +X | +Y |
| `Front XZ` | +X | +Z |
| `Right YZ` | +Y | +Z |

Use `Top XY` for the top-down scene from 1.2. For a side-scroller where the player runs along X and jumps along Z, choose `Front XZ`.

<aside class="callout important" markdown="1">
<span class="label">Important</span>

Use the same plane for the scene and the player. In <code class="name">PF_FirstScene</code>, set <strong class="w2d">Plane</strong> to `Top XY`. In <code class="name">BP_FirstScenePawn</code>, check <strong class="w2d">Transform Plane</strong> on both <strong class="w2d">World2D Collision</strong> and <strong class="w2d">World2D Component</strong>, then check <strong class="w2d">Plane</strong> on <strong class="w2d">World2D Camera</strong>. All three should read `Top XY`.

</aside>

<!-- （建议配图：并排展示 Top XY、Front XZ、Right YZ 下的同一角色。每格只画向右、向上两支箭头，沿用 UE 的红 X、绿 Y、蓝 Z，并在箭头旁标出轴名。） -->
<figure class="guide-figure">
  <a href="{{ '/assets/images/getting-started/world-planes.png' | relative_url }}"><img src="{{ '/assets/images/getting-started/world-planes.png' | relative_url }}" alt="Three Plane dropdown values with labeled axis diagrams: Top XY uses X right and Y up, Front XZ uses X right and Z up, and Right YZ uses Y right and Z up." width="921" height="294" loading="lazy"></a>
  <figcaption>Each diagram shows the positive world axes pointing right and up for that Plane setting.</figcaption>
</figure>

## Place and size an object

In <code class="name">PF_FirstScene</code>, select <code class="name">Wall</code> in the <strong class="w2d">World2D Outliner</strong>. These settings in <strong class="ue">Details</strong> place the wall from 1.2:

| Setting | Value | What you see |
| --- | --- | --- |
| <strong class="w2d">Transform → Location</strong> | `(200, 0, 0)` | The wall's anchor sits 200 cm to the right of the Prefab origin. Move the Prefab and the wall moves with it. |
| <strong class="w2d">Image → Draw Size</strong> | `(40, 220)` | The wall is 40 cm wide and 220 cm tall. Its <strong class="w2d">Tint</strong> fills the rectangle even with <strong class="w2d">Texture</strong> empty. |

Hold <kbd>M</kbd> in the Prefab viewport and drag with the left mouse button from the wall’s left edge to its right edge. The width should read about 40 cm. If it looks twice as wide, check <strong class="w2d">Draw Size Scale</strong> and the parent’s scale. Both are `1` in this example.

On a component, <strong class="w2d">Size Mode</strong> lets you choose the units. Use `World Units` to size an image in centimeters, or `Screen Pixels` to keep its on-screen size as the camera zooms.

## Choose a pivot

With <code class="name">Wall</code> selected, open <strong class="ue">Details</strong> → <strong class="w2d">Image → Pivot</strong>. The pivot picks the point on the image that sits at <strong class="w2d">Location</strong>. The top-left corner is `(0, 0)`. Start with `(0.5, 0.5)` to put the center at the anchor, then change it to `(0, 1)`.

<aside class="callout tip" markdown="1">
<span class="label">Tip</span>

Watch the wall’s bottom-left corner. It now sits exactly where the center used to be. <strong class="w2d">Location</strong> still reads `(200, 0, 0)`.

</aside>

<!-- （建议配图：两图保持同一视口、同一缩放，在 (200, 0) 画同一个十字。左图标 Pivot (0.5, 0.5)，墙以十字为中心；右图标 Pivot (0, 1)，墙从十字向右、向上延伸。） -->
<figure class="guide-figure">
  <a href="{{ '/assets/images/getting-started/pivot-at-wall.png' | relative_url }}"><img src="{{ '/assets/images/getting-started/pivot-at-wall.png' | relative_url }}" alt="Two Prefab viewport captures at the same scale. A red cross marks the wall’s fixed anchor at its center and then at its bottom-left corner." width="588" height="425" loading="lazy"></a>
  <figcaption>The cross marks the same location in both views. Changing Pivot moves the rectangle around that point.</figcaption>
</figure>

Set <strong class="w2d">Pivot</strong> back to `(0.5, 0.5)` to restore the wall from 1.2.
