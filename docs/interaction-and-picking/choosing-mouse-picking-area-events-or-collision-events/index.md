---
title: "Choosing Mouse Picking, Area Events or Collision Events"
chapter: 10
order: 1
section: "10.1"
permalink: /interaction-and-picking/choosing-mouse-picking-area-events-or-collision-events/
---

Choose the event from what the player is doing. Use mouse picking when a pointer must land on visible artwork. Use an area event when a character enters a named zone. Use a collision event when two physical shapes touch, block or overlap.

For a chest, the proximity volume can show an F prompt while the input opens the chest. For a picture of a drawer, paint an <strong class="w2d">Image Region</strong> and listen for its click. Neither interaction needs to measure the distance from the player every Tick.
