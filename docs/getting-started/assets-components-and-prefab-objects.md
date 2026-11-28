---
title: Choosing Assets, Components and Prefab Objects
chapter: 1
order: 4
permalink: /getting-started/assets-components-and-prefab-objects/
---

## A floor and a wall

Open <code class="name">PF_FirstScene</code> and select <code class="name">Wall</code> in the <strong class="w2d">World2D Outliner</strong>. This <strong class="w2d">Image</strong> object stores the wall's <strong class="w2d">Draw Size</strong> and <strong class="w2d">Tint</strong>. Its `BlockAll` collision preset makes the wall solid.

<aside class="callout tip" markdown="1">
<span class="label">Tip</span>

Change the wall’s <strong class="w2d">Tint</strong> in <strong class="ue">Details</strong>. The wall changes color and the floor keeps its original tint. Each <strong class="w2d">Image</strong> object stores its own settings.

</aside>

## A player

Open <code class="name">BP_FirstScenePawn</code>. To change the green square's size or color, select <strong class="w2d">World2D Component</strong> in <strong class="ue">Components</strong> and edit <strong class="w2d">Draw Size</strong> or <strong class="w2d">Tint</strong> in <strong class="ue">Details</strong>. To change how fast it moves, select <strong class="w2d">World2D Movement</strong> and edit <strong class="w2d">Max Control Speed</strong>.

<!-- （建议配图：并排展示两处操作。左侧在场景 Prefab 中选中 Wall，圈出 Tint；右侧在 Pawn 蓝图中选中 World2D Movement，圈出 Max Control Speed。） -->
<figure class="guide-figure">
  <a href="{{ '/assets/images/getting-started/object-and-component.png' | relative_url }}"><img src="{{ '/assets/images/getting-started/object-and-component.png' | relative_url }}" alt="Tint on the Wall Prefab object beside Max Control Speed on the Pawn’s World2D Movement component." width="1010" height="214" loading="lazy"></a>
  <figcaption>Change the wall’s color on the Prefab object. Change the player’s speed on its movement component.</figcaption>
</figure>

## A pickup

For a heart that drops into the scene, use an <strong class="ue">Actor</strong> with a World2D visual and a collision component. When the player overlaps it, restore health and remove that heart. Every heart can share the same spinning <strong class="w2d">Sequence</strong>.

If the heart is drawn into a background and clicking it just opens a description, add an <strong class="w2d">Image Region</strong> over it. Put the description in the region's <strong class="w2d">Data</strong> and read it on click. <strong class="w2d">Data</strong> uses Unreal's <strong class="ue">Instanced Struct</strong>, so you can choose a struct with the fields your item needs. UE 5.8 includes this type even when the legacy <strong class="ue">Struct Utils</strong> plugin is off.
