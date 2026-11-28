---
title: "Building a Dark Room with a Cursor-Controlled Light"
chapter: 9
order: 7
section: "9.7"
permalink: /lighting/building-a-dark-room-with-a-cursor-controlled-light/
---

Start with a dark global setting and a room Image that receives local light. Give the player’s view a point light with a soft falloff. Convert the mouse position through the active World2D camera and move the light to that world-plane position.

Move the pointer from the center of the window into each corner. The bright patch should stay under it after a window resize. If it drifts, compare the screen coordinates you pass to the camera with the coordinate space of the originating widget. Keep the case-file panel’s hit testing separate from the moving light.

<p class="illustration" id="fig-9.7-01" lang="zh-CN"><code class="figure-id">FIG-9.7-01</code> （建议配图：房间中光斑位于鼠标下方，旁边显示从鼠标坐标到 World2D 光源位置的关键节点。）</p>
