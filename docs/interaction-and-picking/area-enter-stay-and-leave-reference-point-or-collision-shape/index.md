---
title: "Area Enter, Stay & Leave: Reference Point or Collision Shape"
chapter: 10
order: 7
section: "10.7"
permalink: /interaction-and-picking/area-enter-stay-and-leave-reference-point-or-collision-shape/
---

Choose Reference Point for an area that should react when a character’s designated point crosses the boundary. Choose the collision-shape trigger when the character’s footprint should count. Enable area detection on the participating body and check both use the same plane.

Bind Area Entered and Area Left for a prompt. Enable the Stay event only when something must repeat while the <strong class="ue">Actor</strong> remains inside, then choose a Stay Event Interval. Test a large character stepping in just far enough for its edge to cross while its center stays outside.
