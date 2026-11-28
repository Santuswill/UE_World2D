---
title: "Draw Size, Pivot, Offset & Component Scale"
chapter: 2
order: 3
section: "2.3"
permalink: /rendering-and-visuals/draw-size-pivot-offset-and-component-scale/
---

Size the picture first. In World Units, <strong class="w2d">Draw Size</strong> sets its dimensions in centimeters. Use a bottom-center pivot, (0.5, 1), for a standing character whose <strong class="ue">Actor</strong> origin is at its feet. The character can then change from short to tall artwork while the feet stay on the ground.

If you need to move the picture independently of the body, keep collision on the root and offset the visual child. Check Draw Size Scale and Use Component Scale before resizing the source art. For a quick test, double only one scale value and watch which parts move or grow.
