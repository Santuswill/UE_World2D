---
title: "Screen, World & Map Coordinates"
chapter: 4
order: 4
section: "4.4"
permalink: /cameras-and-map-views/converting-between-screen-world-plane-and-map-coordinates/
---

Choose the conversion by the source of the pointer position. A click in a map widget uses the widget’s local geometry.

<h2 id="convert-a-pointer-position">Convert a pointer position</h2>

| Starting coordinate | Blueprint conversion | Input to supply |
| --- | --- | --- |
| Cursor on the game screen | <strong class="w2d">Screen To World</strong> | Use the active World2D camera and screen position. Check success before using the world point for aim. |
| World point to show on the screen | <strong class="w2d">World To Screen</strong> | Use the same camera and world point. The result belongs to that view. |
| Click inside a minimap | <strong class="w2d">Map To World</strong> | Convert the pointer to the map widget’s local coordinates first. Supply the map widget’s actual size as <strong class="w2d">Pixel Size</strong>. |
| World position to mark in the map | <strong class="w2d">World To Map</strong> | Use the map’s plane, center, width and actual widget size. |

Check a round trip near a corner after resizing the window. A result that lines up only at the center often indicates a mismatch between widget size and viewport size.
