---
title: "Following a Target: Offsets, Smoothing & Dead Zones"
chapter: 4
order: 3
section: "4.3"
permalink: /cameras-and-map-views/following-a-target-offsets-smoothing-and-dead-zones/
---
Open <code class="name">BP_FirstScenePawn</code> and select its World2D Camera. Getting Started left Enable Follow off so you could see the player cross a fixed frame. Turn it on and set <strong class="w2d">Follow Mode</strong> to <code>Player Pawn</code>. Start with the dead zone and smoothing off.

In Play, walk parallel to Wall in <code class="name">PF_FirstScene</code>. The player should stay near the center while the wall moves across the screen. Turn on the dead zone and take a few small steps: the player can now move within the frame before the camera follows. Turn on Smooth Follow last to see how quickly the camera catches up.

Use Follow Target Offset to track a point on the target, or View Offset to shift the shot, for example to look ahead. After a teleport, Snap Follow To Target brings the camera directly to the target.
