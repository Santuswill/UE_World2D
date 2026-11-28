---
title: "Sight: Range, Field of View, Facing & Occlusion"
chapter: 11
order: 2
section: "11.2"
permalink: /ai-perception/sight-range-field-of-view-facing-and-occlusion/
---

Set the Sight range and angle on the listener. Angle is the full opening: 120° covers 60° on either side of forward. Decide what controls its facing. If the picture flips on a visual child but the listener uses a different component’s rotation, the guard may appear to look one way while sensing the other. Update facing when the patrol turns.

Enable the sight overlay and walk around the guard at a fixed distance. Test the edge of the cone before adding obstacles. For a wall that should block sight, include its object type in the occlusion query and check how much signal passes through each obstacle.
