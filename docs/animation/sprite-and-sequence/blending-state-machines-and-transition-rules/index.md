---
title: "Blending, State Machines & Transition Rules"
chapter: 8
order: 8
section: "8.2.6"
permalink: /animation/sprite-and-sequence/blending-state-machines-and-transition-rules/
---

Use a state machine when an action has a clear start and end. Connect Entry to Idle, transition to Walk when speed passes your threshold, and return when the character slows. Use different enter and leave thresholds if the speed hovers near the boundary.

For a one-time action, use a non-looping Play node. A transition can then check Animation Finished. A looping state needs another condition or an exit-time rule. To blend skeletal clips along a numeric speed axis, follow the Spine <strong class="w2d">Blend 1D</strong> example in <a href="{{ '/animation/spine/locomotion-with-blend-1d-forward-and-backward-movement/' | relative_url }}">8.3.4 · Locomotion with Blend 1D: Forward and Backward Movement</a>.
