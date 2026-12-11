---
title: "Drawing Paths with the Line Component"
chapter: 3
order: 8
section: "3.8"
permalink: /rendering-and-visuals/drawing-paths-with-the-line-component/
---

## Draw an open path

1. In an Actor Blueprint, choose **Add Component** → **World2D Line Component**. Each component draws one open path. Set **Plane** to **Top XY**, **Front XZ** or **Right YZ** to match your scene.
2. Enter the following **Points** in sequence, starting with `(0, 0)`, `(150, 0)`, `(150, 100)`. These are 2D coordinates in the component’s local plane. Place the Actor in view of a World2D camera. The line should turn once at the middle point. Set the **Points** array from Blueprint to update the path during play.
3. Set **Line Width** to `8` and **Width Mode** to **Screen Pixels** for an eight-pixel-wide line as the camera zooms. Choose **World Units** for a path whose apparent width changes with zoom. **Line Width** is the full width. Set **Tint** for color and opacity.
4. Choose the **Layer** that should contain the path. Set **Order In Layer** to control which of two overlapping lines on the same layer draws in front.

## Repeat a material along the path

Leave **UI Material** empty for the built-in solid line. To draw dashes or animated markers, assign your own **User Interface** material. In UV channel 0, **U** is the accumulated world distance from the first point divided by **Repeat Length**. **V** goes from 0 to 1 across the width. U continues through bends, so a repeating pattern keeps its phase at the middle point.

For example, set **Repeat Length** to `64` and feed `Frac(TexCoord[0].R)` into a mask that shows only the first half of each repeat. This gives a 32-world-unit dash followed by a 32-unit gap. Connect the dash mask to **Opacity** and your chosen color to **Final Color**. The line applies its **Tint** to the material output. Leave Tint white at full opacity to preserve the material color. To animate just one line, create a dynamic material instance, assign it to the line’s **UI Material** and set parameters on that instance.
