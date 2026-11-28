---
title: "Motion Modes, Sliding & Facing"
chapter: 5
order: 3
section: "5.3"
permalink: /collision-and-movement/floating-and-grounded-movement/
---

Select World2D Movement on the moving Actor. Its motion mode determines whether the body needs ground support.

<h2 id="choose-floating-or-grounded-motion">Choose floating or grounded motion</h2>

| Motion Mode | Where to use it | Configure on World2D Movement |
| --- | --- | --- |
| Floating | Top-down movement or free flight | Feed two-axis input to <strong class="w2d">Add Movement Input 2D</strong>. For gravity-free flight, set <strong class="w2d">Gravity Scale</strong> to zero. Adjust <strong class="w2d">Max Control Speed</strong>, <strong class="w2d">Control Acceleration</strong> and <strong class="w2d">Control Deceleration</strong>. |
| Grounded | Side-view movement with gravity and floor support | Use a vertical plane such as <strong class="w2d">Front XZ</strong>. Place the collision root above a blocking floor and check <strong class="w2d">Is Grounded</strong> after it settles. |

For a side-view test, set the Prefab, collision, visual and camera to the same vertical plane. A short floor and a single ledge are enough to test a jump and a landing.

<h2 id="slide-along-walls-and-climb-small-steps">Slide along walls and climb small steps</h2>

Choose Slide for the control collision response if the player should keep moving along a wall. Walk diagonally into a straight wall. The blocked component of the motion should stop while the movement along the wall continues.

For a grounded body, set Max Step Height for small ledges, Max Floor Angle for walkable inclines and Floor Probe Distance for nearby support. Place a low lip beside a deliberately high step. Tune against both so the runner can cross the lip without climbing a wall.

<h2 id="read-speed-and-facing-for-animation">Read speed and facing for animation</h2>

Read Speed and Movement Angle from the movement component for animation. Speed tells you how fast the body actually travels. In a side view, speed also includes vertical travel. Movement Angle reads 0° for right and 90° for up and keeps its last direction near rest. A character can aim right while moving left, so decide separately what controls its facing.

For a runner, drive horizontal facing from the horizontal movement or input and keep the previous side while idle. Feed grounded/falling state to the jump animation. Jump straight up while facing left. The body should keep facing left through the jump.
