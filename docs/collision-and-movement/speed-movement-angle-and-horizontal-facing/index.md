---
title: "Speed, Movement Angle & Horizontal Facing"
chapter: 5
order: 9
section: "5.9"
permalink: /collision-and-movement/speed-movement-angle-and-horizontal-facing/
---

Read Speed and Movement Angle from the movement component for animation. Speed tells you how fast the body actually travels. In a side view, speed also includes vertical travel. Movement Angle reads 0° for right and 90° for up and keeps its last direction near rest. A character can aim right while moving left, so decide separately what controls its facing.

For a runner, drive horizontal facing from the horizontal movement or input and keep the previous side while idle. Feed grounded/falling state to the jump animation. Jump straight up while facing left. The body should keep facing left through the jump.
