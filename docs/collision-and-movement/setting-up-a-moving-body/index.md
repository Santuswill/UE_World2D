---
title: "Setting Up a Moving Body"
chapter: 5
order: 1
section: "5.1"
permalink: /collision-and-movement/setting-up-a-moving-body/
---

Make <strong class="w2d">World2D Collision</strong> the root of a <strong class="ue">Pawn</strong> or moving <strong class="ue">Actor</strong>. Give it a shape that fits the part that should touch walls. Attach the picture as a child. Add <strong class="w2d">World2D Movement</strong> and choose the same plane that the camera and collision use.

Start with a slow test. Feed Add Movement Input 2D a unit direction while the movement key is held. Enable the collision overlay and approach a straight wall. The shape should stop at the wall and the picture should stay aligned with it.

<p class="illustration" id="fig-5.1-01" lang="zh-CN"><code class="figure-id">FIG-5.1-01</code> （建议配图：显示移动 Pawn 的组件树、碰撞根、视觉子组件及平面设置。）</p>
