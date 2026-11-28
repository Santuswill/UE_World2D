---
title: "Camera Follow & Bounds"
chapter: 4
order: 2
section: "4.2"
permalink: /cameras-and-map-views/following-a-target-offsets-smoothing-and-dead-zones/
---

Use the active camera’s Follow settings for tracking. Supply bounds when the view must stop at a room edge.

<h2 id="follow-a-moving-target">Follow a moving target</h2>

Select the <strong class="w2d">World2D Camera</strong> and enable <strong class="w2d">Enable Follow</strong> in <strong class="ue">Details</strong> → <strong class="w2d">Follow</strong>.

| Follow Mode | Use it for | Set it up |
| --- | --- | --- |
| Player Pawn | Track the player through possession changes | Enable follow on the active camera. Move the possessed Pawn and check that the scene scrolls. |
| Custom | Track a particular Actor | Assign <strong class="w2d">Follow Target</strong>. Use <strong class="w2d">Follow Target Offset</strong> to track a point offset from that Actor. |
| None | Hold a fixed shot | Set <strong class="w2d">Camera Center</strong> to the desired plane position. |

<strong class="w2d">View Offset</strong> shifts the composition. A dead zone lets the target move within the frame before the camera reacts. Enable <strong class="w2d">Smooth Follow</strong> and adjust <strong class="w2d">Follow Interp Speed</strong> for the catch-up rate. After a teleport, call <strong class="w2d">Snap Follow To Target</strong> for an immediate cut.

<h2 id="clamp-the-view-to-a-room">Clamp the view to a room</h2>

1. In the Prefab Editor, create a finite rectangular <strong class="w2d">ShapeArea</strong> enclosing the camera’s allowed region. For a first test, make the rectangle larger than the visible frame.
2. In Blueprint, resolve the area reference on the running Prefab instance. Call <strong class="w2d">Get Area Bounds 2D</strong> and check success.
3. Pass the minimum and maximum points to <strong class="w2d">Set Camera Bounds</strong> on the active camera. Walk to each edge. If a moved or scaled room clamps in the wrong place, check the instance reference and camera plane.

<p class="illustration" id="fig-11.4-01" lang="zh-CN"><code class="figure-id">FIG-11.4-01</code> （建议配图：同一张组合图展示 Prefab 的边界矩形，以及 Get Area Bounds 2D 到 Set Camera Bounds 的接线。）</p>
