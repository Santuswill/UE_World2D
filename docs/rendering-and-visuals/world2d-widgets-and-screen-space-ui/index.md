---
title: "Scene Widgets & Screen-Space UI"
chapter: 3
order: 7
section: "3.7"
permalink: /rendering-and-visuals/world2d-widgets-and-screen-space-ui/
---

Choose where a widget should appear before choosing the component. A sign on a wall can share the wall’s draw order, a nameplate can track an Actor on screen, and a HUD can stay fixed at the viewport edge.

| Where the UI belongs | What to use | Where to set it up |
| --- | --- | --- |
| Inside the 2D scene, with other objects able to draw in front | <strong class="w2d">World2D Component</strong> with <strong class="w2d">Widget</strong> source | In the Actor Blueprint, select the component and configure <strong class="ue">Details</strong> → <strong class="w2d">Source</strong>. |
| At an Actor’s screen position, such as a floating nameplate | Unreal <strong class="ue">Widget Component</strong> | Add it to the Actor, assign <strong class="w2d">Widget Class</strong>, set <strong class="w2d">Space</strong> to <strong class="w2d">Screen</strong>, and position the component above the Actor. |
| Fixed to the screen, such as health counters or pause buttons | <strong class="ue">User Widget</strong> added to the viewport | In the owning player’s Blueprint, call <strong class="ue">Create Widget</strong> with the HUD class, then <strong class="ue">Add to Viewport</strong> on the return value. |

## Place a widget in the scene

1. Create a User Widget Blueprint for the panel. On the Actor’s World2D component, set <strong class="w2d">Animation Mode</strong> to <strong class="w2d">Direct</strong>, <strong class="w2d">Source Type</strong> to <strong class="w2d">Widget</strong>, then assign <strong class="w2d">Widget Class</strong>.
2. In <strong class="w2d">World2DCommon</strong>, set <strong class="w2d">Draw Size</strong> for the layout and <strong class="w2d">Layer Name</strong> for its place in the scene. Move another visual across the panel to verify its draw order.
3. For clickable controls, enable <strong class="w2d">Widget Interaction</strong> on the component and check hit testing on the UMG controls. If scene clicks stop working beneath a decorative screen overlay, check that overlay’s hit-test visibility.

## Tooltips and menus on a scene widget

Enable **Widget Interaction** on the hosting component and set **Tool Tip Text** or a tooltip widget on the UMG control the player will hover. Move the pointer across two child controls during play to check that each displays its own tooltip.

For a context menu added to the viewport, call **Get Viewport Pointer Event** inside the hosted widget's mouse handler and use the returned event's screen position to place the menu. Use the incoming widget event for hit tests inside the panel. This keeps the menu under the cursor even when the panel has moved or the camera has zoomed.
