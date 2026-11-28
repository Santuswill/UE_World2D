---
title: "Previewing Sequences & Diagnosing Animation Graph Errors"
chapter: 8
order: 11
section: "8.2.9"
permalink: /animation/sprite-and-sequence/previewing-sequences-and-diagnosing-animation-graph-errors/
---

Hover over a Sequence in the <strong class="ue">Content Browser</strong> to see the moving thumbnail. Open the asset and scrub its playback frames if a particular pose looks wrong. Preview the bare Sequence before examining directional selection, action priority or state transitions.

For an <strong class="w2d">Animation Blueprint</strong> error, compile and follow the diagnostic to the graph. Check the selected variable, the type expected on the receiving pin and the path to Output. If the asset preview works but the character stays still, inspect the component’s Animation Mode, <strong class="w2d">Animation Class</strong> and runtime input values.
