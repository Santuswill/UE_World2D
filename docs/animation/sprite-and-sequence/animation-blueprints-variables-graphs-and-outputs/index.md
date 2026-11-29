---
title: "Animation Graphs, States & Actions"
chapter: 8
order: 3
section: "8.3"
permalink: /animation/sprite-and-sequence/animation-blueprints-variables-graphs-and-outputs/
---

Use a World2D Animation Blueprint for clips selected by movement, actions or other gameplay variables.

<figure class="guide-figure guide-figure--screenshot" id="idle-move-preview">
  <a href="{{ '/assets/images/animation/idle-move-state-machine.png' | relative_url }}" style="width: 100%;"><img src="{{ '/assets/images/animation/idle-move-state-machine.png' | relative_url }}" width="1920" height="1039" style="width: 100%; height: auto;" alt="Animation Blueprint preview showing transitions between Idle and Move, with Move active and the preview Speed set to 30."></a>
</figure>

<h2 id="connect-a-pose-to-output">Connect a pose to Output</h2>

Create a World2D <strong class="w2d">Animation Blueprint</strong> and open its animation graph. Start with a single Play node connected to Output. Compile it and assign its <strong class="w2d">Animation Class</strong> to the World2D component in Animation Blueprint mode. This gives you a working pose before you add conditions.

Add a numeric speed or Boolean movement variable and use it to choose idle or walk. Update the value from the owning <strong class="ue">Actor</strong>’s actual movement. When a variable type changes, compile and follow the diagnostic to the affected pin or connection. Replace an incompatible input with one of the required type.

<div id="fig-8.2.5-01"></div>

<h2 id="choose-states-and-transitions">Choose states and transitions</h2>

Use a state machine when an action has a clear start and end. Connect Entry to Idle, transition to Walk when speed passes your threshold, and return when the character slows. Use different enter and leave thresholds if the speed hovers near the boundary.

For a one-time action, use a non-looping Play node. A transition can then check Animation Finished. A looping state needs another condition or an exit-time rule. To blend skeletal clips along a numeric speed axis, follow the Spine <strong class="w2d">Blend 1D</strong> example in <a href="{{ '/animation/spine/locomotion-with-blend-1d-forward-and-backward-movement/' | relative_url }}#blend-forward-and-backward-motion">8.5 · Blend forward and backward motion</a>.

<h2 id="interrupt-playback-with-an-action-slot">Interrupt playback with an action slot</h2>

Place an <strong class="w2d">Action Slot</strong> on the graph path between the base animation and Output. Give it a name, such as Default. On the component, call Play Sequence As Action with a nonempty Sequence and the same slot. Check the returned result when another action may already be playing.

For example, let a hurt reaction interrupt an attack by giving it higher priority. A lower-priority request cannot interrupt the current action. Bind On Action Ended when gameplay cares about completion or interruption. When the slot clears, the base graph supplies the picture again.

<div id="fig-8.2.7-01"></div>

<h2 id="override-a-shared-animation-graph">Override a shared animation graph</h2>

Use a child <strong class="w2d">Animation Blueprint</strong> when a character shares its parent’s behavior but needs an allowed graph override. Make the shared locomotion logic in the parent, compile it, then open the child and override the part that actually differs.

Use an animation configuration instance for exposed values such as an alternative animation or threshold. Choose its parent configuration or animation class and override only the needed value. Test the base and variant side by side. A new transition shared by both characters belongs in their common graph.

<h2 id="diagnose-a-missing-pose">Diagnose a missing pose</h2>

Hover over a Sequence in the <strong class="ue">Content Browser</strong> to see the moving thumbnail. Open the asset and scrub its playback frames if a particular pose looks wrong. Preview the bare Sequence before examining directional selection, action priority or state transitions.

For an <strong class="w2d">Animation Blueprint</strong> error, compile and follow the diagnostic to the graph. Check the selected variable, the type expected on the receiving pin and the path to Output. If the asset preview works but the character stays still, inspect the component’s Animation Mode, <strong class="w2d">Animation Class</strong> and runtime input values.
