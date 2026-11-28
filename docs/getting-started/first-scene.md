---
title: Your First Playable Scene
chapter: 1
order: 2
permalink: /getting-started/first-scene/
---

## Add a floor and a wall

<aside class="callout important" markdown="1">
<span class="label">Important</span>

The <strong class="ue">Pawn</strong>'s <code>Direct</code> → <code>Image</code> component can draw a rectangle with an empty <strong class="w2d">Texture</strong>, just like a Prefab <strong class="w2d">Image</strong>.

</aside>

1. In the <strong class="ue">Content Browser</strong>, create and open a folder named <code class="name">FirstScene</code>. Right-click an empty spot and choose <strong class="w2d">World2D → World2D Prefab</strong>. Name it <code class="name">PF_FirstScene</code>.
2. Double-click <code class="name">PF_FirstScene</code>. Click <strong class="w2d">Prefab Settings</strong> in the top toolbar. In the <strong class="ue">Details</strong> panel on the right, expand <strong class="w2d">Prefab</strong> and set <strong class="w2d">Plane</strong> to `Top XY`. This gives you a top-down view.
3. Right-click an empty spot in the <strong class="w2d">World2D Outliner</strong>. Open <strong class="w2d">New Object</strong> and click <strong class="w2d">Image</strong> under <strong class="w2d">Simple</strong>. Select the new row and press <kbd>F2</kbd> to name it <code class="name">Floor</code>.
4. With <code class="name">Floor</code> selected, find <strong class="w2d">Image</strong> in the right-hand <strong class="ue">Details</strong> panel. Leave <strong class="w2d">Texture</strong> at `None`. Set <strong class="w2d">Draw Size</strong> to `X = 1000, Y = 600` and <strong class="w2d">Pivot</strong> to `(0.5, 0.5)`. Click the <strong class="w2d">Tint</strong> swatch and pick a dark blue. You should see a wide blue rectangle.
5. Click <strong class="w2d">Prefab Settings</strong> again to clear the selection. Use the same Outliner menu to add a second <strong class="w2d">Image</strong> named <code class="name">Wall</code>. Both names should line up at the same level in the Outliner. Select each row in turn and enter the settings below. Leave <strong class="w2d">Texture</strong> empty on both.

| Details field | <code class="name">Floor</code> | <code class="name">Wall</code> |
| --- | --- | --- |
| <strong class="w2d">Transform → Location (X, Y, Z)</strong> | `(0, 0, 0)` | `(200, 0, 0)` |
| Image → Draw Size (X, Y) | `(1000, 600)` | `(40, 220)` |
| Image → Pivot (X, Y) | `(0.5, 0.5)` | `(0.5, 0.5)` |
| <strong class="w2d">Image → Tint</strong> | Dark blue, Alpha 1 | Pale yellow, Alpha 1 |
| <strong class="w2d">Sorting → Layer Name</strong> | <code class="name">Background</code> | <code class="name">World</code> |
| <strong class="w2d">Collision</strong> → <strong class="ue">Collision Presets</strong> | `NoCollision` | `BlockAll` |

If the collision preset is grayed out, turn off <strong class="w2d">Use Asset Settings</strong> in the <strong class="w2d">Collision</strong> section first. Above the Prefab viewport, turn on <strong class="w2d">Collision Shapes</strong>. The pale wall should have a collision outline and the blue floor should have none. Click <strong class="ue">Save</strong>.

<!-- （建议配图：第一张圈出上栏 Prefab Settings 和右侧 Details → Prefab → Plane 的 Top XY。第二张选中 Floor，保留 Texture 为 None、Draw Size 为 1000 × 600、Tint 色块和蓝色地面。第三张选中 Wall，拍到同级的两个对象、墙的碰撞轮廓和右侧 BlockAll。） -->
<figure class="guide-figure">
  <a href="{{ '/assets/images/getting-started/floor-and-wall.png' | relative_url }}"><img src="{{ '/assets/images/getting-started/floor-and-wall.png' | relative_url }}" alt="Prefab Settings and Top XY, the Floor image with an empty Texture field, and the Wall with the BlockAll collision preset." width="949" height="570" loading="lazy"></a>
  <figcaption>Floor and Wall are siblings in the Outliner. The floor gets its color from Tint. Only the wall blocks the player.</figcaption>
</figure>

## Make the player

1. In the <strong class="ue">Content Browser</strong>, open <code class="name">FirstScene</code>, right-click an empty spot, and choose <strong class="ue">Blueprint Class → Pawn</strong>. Name it <code class="name">BP_FirstScenePawn</code> and double-click it.
2. In the Blueprint's <strong class="ue">Components</strong> panel, click <strong class="ue">Add</strong> to find each component below. Select the component in the tree to edit its <strong class="ue">Details</strong> on the right.

| Component | What to set |
| --- | --- |
| <strong class="w2d">World2D Collision</strong> | Drag it onto <strong class="ue">DefaultSceneRoot</strong> to make it the root. Set <strong class="w2d">Transform Plane</strong> to `Top XY`. Expand <strong class="w2d">Shape</strong>, choose `Circle`, and set its radius to `20`. Set <strong class="ue">Collision Presets</strong> to `BlockAllDynamic`. |
| <strong class="w2d">World2D Component</strong> | Add it under the collision root and leave its relative <strong class="ue">Location</strong> at `(0, 0, 0)`. In the right-hand <strong class="ue">Details</strong> panel, open <strong class="w2d">Source</strong>. Set <strong class="w2d">Animation Mode</strong> to `Direct`, choose `Image` for <strong class="w2d">Source Type</strong>, and leave <strong class="w2d">Texture</strong> at `None`. |
| <strong class="w2d">World2D Movement</strong> | Set <strong class="w2d">Motion Mode</strong> to `Floating`, <strong class="w2d">Max Control Speed</strong> to `300`, and <strong class="w2d">Control Collision Response</strong> to `Slide`. |
| <strong class="w2d">World2D Camera</strong> | Set <strong class="w2d">Plane</strong> to `Top XY` and <strong class="w2d">Ortho Width</strong> to `1200`. Turn on <strong class="w2d">Auto Activate When Possessed</strong>. To keep the camera still, turn off <strong class="w2d">Enable Follow</strong> and <strong class="w2d">Use Owner Location</strong>. Leave <strong class="w2d">Camera Center</strong> at `(0, 0)`. |

With <strong class="w2d">World2D Component</strong> selected, open <strong class="w2d">World2DCommon</strong> in <strong class="ue">Details</strong>. Set <strong class="w2d">Draw Size</strong> to `(40, 40)`, <strong class="w2d">Pivot</strong> to `(0.5, 0.5)`, and <strong class="w2d">Tint</strong> to bright green. Keep <strong class="w2d">Size Mode</strong> at `World Units` and <strong class="w2d">Layer Name</strong> at <code class="name">World</code>. The square is now centered on the Pawn's circular collision shape.

<!-- （建议配图：在 Pawn 蓝图的 Components 树中选中碰撞根下的 World2D Component。右侧展开 Source，标出 Direct、Image 和空的 Texture；展开 World2DCommon，标出 40 × 40 的 Draw Size、居中 Pivot 和绿色 Tint。配一张试玩时绿色方块位于蓝色地面上的小图。） -->
<figure class="guide-figure">
  <a href="{{ '/assets/images/getting-started/pawn-image.png' | relative_url }}"><img src="{{ '/assets/images/getting-started/pawn-image.png' | relative_url }}" alt="The collision root and World2D image component, its 40 × 40 size and green Tint, Direct and Image source settings, and the square in play." width="897" height="397" loading="lazy"></a>
  <figcaption>Select the image component under the collision root. A green Tint and a Draw Size of 40 × 40 give the player its appearance.</figcaption>
</figure>

## Connect WASD

This example uses <strong class="ue">Enhanced Input</strong>. If the input asset types are missing, enable it in <strong class="ue">Edit → Plugins</strong>.

In the <strong class="ue">Content Browser</strong>, right-click and choose <strong class="ue">Input → Input Action</strong>. Name it <code class="name">IA_FirstSceneMove</code>. Double-click it and set <strong class="ue">Value Type</strong> to `Axis2D`. In the same folder, choose <strong class="ue">Input → Input Mapping Context</strong> and name it <code class="name">IMC_FirstScene</code>. Open it and add four key mappings for <code class="name">IA_FirstSceneMove</code>. Expand each key's <strong class="ue">Modifiers</strong> list to enter the values below.

| Key | Modifiers, in order | Direction |
| --- | --- | --- |
| <kbd>D</kbd> | None | Right (1, 0) |
| <kbd>A</kbd> | <strong class="ue">Negate</strong> X | Left (−1, 0) |
| <kbd>W</kbd> | <strong class="ue">Swizzle Input Axis Values</strong> (`YXZ`) | Up (0, 1) |
| <kbd>S</kbd> | <strong class="ue">Negate</strong> X → <strong class="ue">Swizzle Input Axis Values</strong> (`YXZ`) | Down (0, −1) |

Open <code class="name">BP_FirstScenePawn</code> and switch to <strong class="ue">Event Graph</strong>. Right-click the graph, search for <code class="name">IA_FirstSceneMove</code>, and add its input event. Drag <strong class="w2d">World2D Movement</strong> from <strong class="ue">Components</strong> into the graph. Drag from its blue pin and choose <strong class="w2d">Add Movement Input 2D</strong>. Connect <strong class="ue">Triggered</strong> to the white execution input and <strong class="ue">Action Value</strong> to <strong class="w2d">Direction</strong>. Leave <strong class="w2d">Scale Value</strong> at `1`. Click <strong class="ue">Compile</strong>, then <strong class="ue">Save</strong>.

<!-- （建议配图：左边展开 S 键的两个修饰器，右边放玩家蓝图接线，完整显示 Triggered、Action Value、Direction 和 Target。） -->
<figure class="guide-figure">
  <a href="{{ '/assets/images/getting-started/wasd-input.png' | relative_url }}"><img src="{{ '/assets/images/getting-started/wasd-input.png' | relative_url }}" alt="S-key mapping with Negate X followed by Swizzle YXZ, and the movement Blueprint with Triggered, Action Value, Direction, and Target connected." width="938" height="640" loading="lazy"></a>
  <figcaption>S sends a negative Y value. The same input event passes the two-axis direction to World2D Movement for all four keys.</figcaption>
</figure>

## Start the scene

In the <strong class="ue">Content Browser</strong>, create a <strong class="ue">Blueprint Class</strong> with <strong class="ue">Player Controller</strong> as its parent. Name it <code class="name">BP_FirstSceneController</code>. Open its <strong class="ue">Event Graph</strong>, drag from <strong class="ue">Event BeginPlay</strong>'s white pin, and choose <strong class="ue">Sequence</strong>. Connect its two outputs as shown below.

| Output | What to connect |
| --- | --- |
| Then 0 | Call <strong class="ue">Add Mapping Context</strong> on the <strong class="ue">Enhanced Input Local Player Subsystem</strong>. Use <code class="name">IMC_FirstScene</code> with priority `0`. |
| Then 1 | Call <strong class="w2d">Spawn World 2D Prefab</strong>. Choose <code class="name">PF_FirstScene</code>, set <strong class="w2d">Origin</strong> to `(0, 0, 0)`, and leave <strong class="w2d">Scale</strong> at `1`. |

<!-- （建议配图：展示完整的 BeginPlay 蓝图，让读者能直接看到两条执行线、Mapping Context 和 Prefab 资产。） -->
<figure class="guide-figure">
  <a href="{{ '/assets/images/getting-started/begin-play.png' | relative_url }}"><img src="{{ '/assets/images/getting-started/begin-play.png' | relative_url }}" alt="The controller’s BeginPlay event runs a Sequence. Then 0 adds IMC_FirstScene, and Then 1 spawns PF_FirstScene." width="1167" height="604" loading="lazy"></a>
  <figcaption>On BeginPlay, add the input mapping context on the first branch and spawn the scene Prefab on the second.</figcaption>
</figure>

1. Compile and save the controller. Create a <strong class="ue">Blueprint Class</strong> with <strong class="ue">GameModeBase</strong> as its parent and name it <code class="name">GM_FirstScene</code>. Open it and click <strong class="ue">Class Defaults</strong>. In <strong class="ue">Details</strong>, set <strong class="ue">Default Pawn Class</strong> to <code class="name">BP_FirstScenePawn</code> and <strong class="ue">Player Controller Class</strong> to <code class="name">BP_FirstSceneController</code>. Compile and save.
2. In the <strong class="ue">Level Editor</strong>, choose <strong class="ue">File → New Level → Empty Level</strong>. Drag a <strong class="ue">Player Start</strong> from <strong class="ue">Place Actors</strong> into the level. Select it and set <strong class="ue">Details → Transform → Location</strong> to `(0, 0, 0)`.
3. Open <strong class="ue">Window → World Settings</strong>. Set <strong class="ue">GameMode Override</strong> to <code class="name">GM_FirstScene</code> and save the level as <code class="name">L_FirstScene</code>.

## Try it

Press <strong class="ue">Play</strong> and click in the viewport. Hold <kbd>D</kbd> until you reach the wall. Keep holding <kbd>D</kbd> and press <kbd>W</kbd>.

<aside class="callout tip" markdown="1">
<span class="label">Tip</span>

The green square should stop at the wall’s left edge, then slide up along it when you add <kbd>W</kbd>. That checks both blocking and sliding.

</aside>

| If this happens | Check this first |
| --- | --- |
| The floor and wall are missing | Check the Prefab selected on <strong class="w2d">Spawn World 2D Prefab</strong>. |
| WASD does nothing | Check the level's <strong class="ue">GameMode Override</strong>, then see whether <strong class="ue">Triggered</strong> fires on the Pawn. |
| You walk through the wall | Check the wall's `BlockAll` profile and the Pawn's collision root. Both use `Top XY`. |
| You get stuck as soon as you start | Check that the floor uses `NoCollision`. |
