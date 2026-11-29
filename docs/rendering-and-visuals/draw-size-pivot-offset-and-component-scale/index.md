---
title: "Size, Alignment & Sockets"
chapter: 3
order: 3
section: "3.3"
permalink: /rendering-and-visuals/draw-size-pivot-offset-and-component-scale/
---

Set the picture’s dimensions and anchor before positioning an attachment. For an Image on an Actor, select the <strong class="w2d">World2D Component</strong> and open <strong class="ue">Details</strong> → <strong class="w2d">World2DCommon</strong>. A Sprite or Sequence supplies its own authored dimensions and pivot.

## Size and alignment

| What should change? | Setting | How to use it |
| --- | --- | --- |
| Size of an Image in the scene | <strong class="w2d">Size Mode</strong>, <strong class="w2d">Draw Size</strong> | Choose <strong class="w2d">World Units</strong> and enter width and height in centimeters. <strong class="w2d">Screen Pixels</strong> uses viewport pixels. Set both dimensions to match the proportions of the artwork. |
| Where the picture meets the component origin | <strong class="w2d">Pivot</strong> | Use `(0.5, 1)` for bottom center. Put the Actor origin at a standing character’s feet so different-height images meet the same ground point. |
| Size of this copy | <strong class="w2d">Draw Size Scale</strong> | Use a uniform multiplier. For example, `2` doubles both dimensions while keeping the normalized pivot. Check <strong class="w2d">Use Component Scale</strong> if the component’s transform also scales the picture. |
| Position of the picture relative to the body | Visual child component’s <strong class="w2d">Transform</strong> → <strong class="w2d">Location</strong> | Keep the collision component at the root. Offset the visual child to align the feet without moving the collision shape. |

## Sprite and Sequence sockets

1. [Place a hand socket in the Sprite editor]({{ '/rendering-and-visuals/images-sprites-and-source-regions/' | relative_url }}#place-a-hand-socket-and-preview-an-item). For a Sequence, set socket keys on the frames where the grip moves. A shared Socket Set keeps the attachment names consistent across animations.
2. In the Actor Blueprint, attach the item’s component to the character’s World2D component at `Hand`. Start with a zero relative location so the item’s pivot lands on the socket. In the Prefab Editor, use [Attach to a socket]({{ '/prefabs/choosing-a-prefab-object-type/' | relative_url }}#attach-to-a-socket).
3. Preview one loop slowly. If the item follows the hand but disappears behind the body, check the socket’s front/behind setting and the child’s <strong class="w2d">Render Placement</strong>.

<div id="fig-2.9-01"></div>
