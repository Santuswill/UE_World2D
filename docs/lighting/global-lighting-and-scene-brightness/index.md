---
title: "Global Lighting & Regions"
chapter: 9
order: 1
section: "9.1"
permalink: /lighting/global-lighting-and-scene-brightness/
---

Set project defaults for the scene and use regions for rooms with a different ambient response.

<h2 id="set-the-base-brightness">Set the base brightness</h2>

Set the scene’s global lighting before placing local lights. In <strong class="ue">Project Settings</strong> → Plugins → World2D, inspect Lighting Defaults. Choose a neutral receiver, such as a white Image, so its own <strong class="w2d">Tint</strong> does not hide the change you are making.

Lower global intensity until unlit areas have the intended brightness. Use the same receiver to compare inside and outside a lighting region. If a particular layer stays bright while the others darken, inspect that layer’s lighting response and the object’s emissive contribution.

<h2 id="blend-between-lighting-regions">Blend between lighting regions</h2>

Open the room in the Prefab Editor, choose <strong class="w2d">Prefab Settings</strong> and expand <strong class="w2d">Lighting Region</strong>. Define the room’s region and the ambient response inside it. Adjust <strong class="w2d">Priority</strong> where two regions overlap and <strong class="w2d">Blend Distance</strong> where the player crosses a boundary.

Use a neutral-colored receiver at a doorway. Start with a narrow transition to locate the boundary, then widen it until the hallway blends into the room over the intended distance.

<p class="illustration" id="fig-9.3-01" lang="zh-CN"><code class="figure-id">FIG-9.3-01</code> （建议配图：显示两个照明区域交叠的边界，标出 Priority 和 Blend Distance。）</p>
