---
title: "Local Lights, Presets & Cursor Lighting"
chapter: 9
order: 2
section: "9.2"
permalink: /lighting/local-lights-color-intensity-radius-and-falloff/
---

Place a Light object for a stationary source or attach a World2D Light component to an Actor that moves.

<h2 id="choose-a-light-shape-and-falloff">Choose a light shape and falloff</h2>

Select a <strong class="w2d">Light</strong> object in the Prefab or a <strong class="w2d">World2D Light</strong> component on an Actor. Set the light type, color and intensity in Details. Check the edge on a neutral receiver before adding glow.

| Light Type | Use it for | Adjust |
| --- | --- | --- |
| Point | A lantern or bulb radiating in all directions | <strong class="w2d">Radius</strong>, <strong class="w2d">Inner Radius</strong> and <strong class="w2d">Distance Falloff</strong> control the bright center and outer edge. |
| Polygon | A light footprint defined by an outline | Edit the polygon vertices to fit the illuminated area. |
| Sector | A flashlight or directed beam | Set the direction, angle and angular falloff, then adjust radius for reach. |

<p class="illustration" id="fig-9.2-01" lang="zh-CN"><code class="figure-id">FIG-9.2-01</code> （建议配图：同一张组合图显示一个局部灯的半径、衰减设置和地面亮区。）</p>

<h2 id="reuse-a-light-preset">Reuse a light preset</h2>

Create a <strong class="w2d">World2D Light</strong> Preset for a repeated lighting setup such as a warm lantern. Set the color, radius, falloff and optional glow once. Assign the preset to placed lights or apply it to a World2D Light component.

Decide whether applying the preset should also apply its filters. Two lanterns may share a color and radius but affect different layers. Place two test lights far enough apart that their illumination does not overlap, then compare the falloff on the same material.

<h2 id="move-a-light-with-the-cursor">Move a light with the cursor</h2>

Start with a dark global setting and a room Image that receives local light. Give the player’s view a point light with a soft falloff. Convert the mouse position through the active World2D camera and move the light to that world-plane position.

Move the pointer from the center of the window into each corner. The bright patch should stay under it after a window resize. If it drifts, compare the screen coordinates you pass to the camera with the coordinate space of the originating widget. Keep the case-file panel’s hit testing separate from the moving light.

<p class="illustration" id="fig-9.7-01" lang="zh-CN"><code class="figure-id">FIG-9.7-01</code> （建议配图：房间中光斑位于鼠标下方，旁边显示从鼠标坐标到 World2D 光源位置的关键节点。）</p>
