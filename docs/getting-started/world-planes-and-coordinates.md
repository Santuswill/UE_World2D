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

<figure class="guide-figure">
  <a href="{{ '/assets/images/getting-started/plane-axes.png' | relative_url }}"><img src="{{ '/assets/images/getting-started/plane-axes.png' | relative_url }}" alt="Axes pointing right and up, respectively: X and Y in Top XY, X and Z in Front XZ, and Y and Z in Right YZ." width="594" height="175" loading="lazy"></a>
  <figcaption>The horizontal arrow points right on screen. The vertical arrow points up.</figcaption>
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

<figure class="guide-figure">
  <a href="{{ '/assets/images/getting-started/wall-pivot.png' | relative_url }}"><img src="{{ '/assets/images/getting-started/wall-pivot.png' | relative_url }}" alt="With a centered pivot, the cross sits in the middle of the wall. With a bottom-left pivot, the same cross sits at its lower-left corner." width="562" height="288" loading="lazy"></a>
  <figcaption>The cross marks the same world location in both diagrams. Changing Pivot moves the wall around it.</figcaption>
</figure>

Set <strong class="w2d">Pivot</strong> back to `(0.5, 0.5)` to restore the wall from 1.2.
