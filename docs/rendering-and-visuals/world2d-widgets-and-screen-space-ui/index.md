---
title: "World2D Widgets & Screen-Space UI"
chapter: 2
order: 10
section: "2.10"
permalink: /rendering-and-visuals/world2d-widgets-and-screen-space-ui/
---

Use a World2D widget when the widget belongs in the scene’s draw order. Choose a Widget Class on the World2D component and size it in the scene. Walk another visual in front of it to check the intended ordering. Enable widget interaction if its controls need pointer input.

For an always-readable name above an <strong class="ue">Actor</strong>, a native <strong class="ue">Widget Component</strong> in Screen space is often simpler. For fixed buttons, health counters and other HUD elements, create a <strong class="ue">User Widget</strong> and add it to the viewport. Keep interactive panels’ hit testing in mind when the scene underneath also handles clicks.
