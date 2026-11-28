---
title: "Floating & Grounded Movement"
chapter: 5
order: 5
section: "5.5"
permalink: /collision-and-movement/floating-and-grounded-movement/
---

Floating movement is a good starting point for a top-down <strong class="ue">Pawn</strong>. Feed a two-axis input into Add Movement Input 2D. Tune Max Control Speed, Control Acceleration and Control Deceleration until starts and stops feel right.

Use Grounded movement for a side-view runner. Choose a vertical plane such as Front XZ, put the Pawn just above a blocking floor and press Play without input. Check Is Grounded after it settles. A Top XY field cannot give world gravity a downward axis in the picture.

For the jump exercises, create <code class="name">PF_SideView</code> and set its Plane to Front XZ. Add a wide Image with a blocking profile as the floor. In a side-view test level, spawn this Prefab and use a Pawn whose collision, visual and camera share Front XZ. Keep <code class="name">PF_FirstScene</code> in Top XY for the other chapters.
