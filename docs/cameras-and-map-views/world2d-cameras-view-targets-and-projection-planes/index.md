---
title: "Camera Setup & Framing"
chapter: 4
order: 1
section: "4.1"
permalink: /cameras-and-map-views/world2d-cameras-view-targets-and-projection-planes/
---

Select the camera on the controlled Pawn or use a World2D Camera Actor for a shot with its own lifetime.

<h2 id="activate-a-camera">Activate a camera</h2>

Add <strong class="w2d">World2D Camera</strong> to a controlled Pawn, or place a World2D Camera Actor for an independent shot. Set the camera’s <strong class="w2d">Plane</strong> to match the scene. On a player-owned camera, enable <strong class="w2d">Auto Activate When Possessed</strong>. In Blueprint, use <strong class="w2d">Get Active World2D Camera</strong> to confirm which camera supplies the view.

Use <strong class="w2d">Blend To World2D Camera</strong> to switch shots, then <strong class="w2d">Restore Previous World2D Camera</strong> to return. If changing <strong class="w2d">Ortho Width</strong> has no visible effect, check the active camera first.

<h2 id="set-view-width-and-pixel-size">Set view width and pixel size</h2>

Ortho Width is the width of the visible world in centimeters. A larger value shows more of the level and makes world-sized artwork smaller on screen. Place two markers a known distance apart and use them to set a useful starting width.

World Units keep a picture the same size in the scene. Screen Pixels keep a screen-sized element legible as the view changes. Double the camera width and compare a world-sized character with a pixel-sized marker. Test a tall window as well as a wide one.
