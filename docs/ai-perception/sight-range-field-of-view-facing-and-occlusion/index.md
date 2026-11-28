---
title: "Sight & Hearing"
chapter: 11
order: 2
section: "11.2"
permalink: /ai-perception/sight-range-field-of-view-facing-and-occlusion/
---

Use Sight for targets inside the listener’s field of view and Hearing for continuous loudness or a reported noise.

<h2 id="tune-the-sight-cone-and-occlusion">Tune the sight cone and occlusion</h2>

Set the Sight range and angle on the listener. Angle is the full opening: 120° covers 60° on either side of forward. Decide what controls its facing. If the picture flips on a visual child but the listener uses a different component’s rotation, the guard may appear to look one way while sensing the other. Update facing when the patrol turns.

Enable the sight overlay and walk around the guard at a fixed distance. Test the edge of the cone before adding obstacles. For a wall that should block sight, include its object type in the occlusion query and check how much signal passes through each obstacle.

<h2 id="emit-and-locate-noise">Emit and locate noise</h2>

Add Hearing on the listener and a hearing stimulus on the source. Call Emit Noise on the source when the noisy event actually happens, for example when a shot is fired. Playing an audio asset alone does not submit this gameplay signal.

Listen for On Noise Heard. Record the reported position so the guard can investigate where the noise happened even if the player moves away. Use Continuous Loudness for a source such as a running machine. Use a single emitted noise for an isolated impact.
