---
title: "Moving Bodies & Collision Responses"
chapter: 5
order: 1
section: "5.1"
permalink: /collision-and-movement/setting-up-a-moving-body/
---

Configure the Pawn’s collision root first, then check the response on the object it touches.

<h2 id="build-a-moving-body">Build a moving body</h2>

Make <strong class="w2d">World2D Collision</strong> the root of a <strong class="ue">Pawn</strong> or moving <strong class="ue">Actor</strong>. Give it a shape that fits the part that should touch walls. Attach the picture as a child. Add <strong class="w2d">World2D Movement</strong> and choose the same plane that the camera and collision use.

Start with a slow test. Feed Add Movement Input 2D a unit direction while the movement key is held. Enable the collision overlay and approach a straight wall. The shape should stop at the wall and the picture should stay aligned with it.

<p class="illustration" id="fig-5.1-01" lang="zh-CN"><code class="figure-id">FIG-5.1-01</code> （建议配图：显示移动 Pawn 的组件树、碰撞根、视觉子组件及平面设置。）</p>

<h2 id="choose-a-collision-response">Choose a collision response</h2>

On the <strong class="w2d">World2D Collision</strong> component, choose the shape that should touch the environment: a circle for a round footprint, a rectangle for a box, or a polygon for a custom outline. Choose a collision preset, or select <strong class="w2d">Custom</strong> to change individual channel responses.

| Response | What happens | Typical use |
| --- | --- | --- |
| Ignore | The pair passes without contact events. | Background decoration |
| Overlap | The bodies can share space. Enable overlap events to report entry and exit. | Pickup radius or trigger |
| Block | A sweep stops at the blocking surface. | Floors and walls |

Check the responses of both objects when debugging a silent trigger or a wall that allows movement.

<h2 id="find-the-source-of-a-collision-shape">Find the source of a collision shape</h2>

For an Image, inspect its general Collision settings. If it should use an explicit profile, turn off Use Asset Settings as needed. For a Sprite or Sequence, inspect both the source’s authored shape and the component or placement that decides whether to use it.

Tiles can supply a cell shape or inherit source geometry. A <strong class="w2d">Shaped Area</strong> can supply a collision component when its collision profile is enabled. Use <strong class="w2d">Collision Shapes</strong> in the <strong class="w2d">Prefab</strong>, then inspect the same location in Play. A selection outline alone tells you nothing about physical blocking.
