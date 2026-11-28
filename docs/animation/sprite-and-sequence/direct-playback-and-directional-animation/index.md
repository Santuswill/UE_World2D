---
title: "Direct Playback & Directional Animation"
chapter: 8
order: 6
section: "8.2.4"
permalink: /animation/sprite-and-sequence/direct-playback-and-directional-animation/
---

On the World2D component, use Direct mode and select Sequence as the source. Assign the sequence and choose whether it should start automatically and loop. From <strong class="ue">Blueprint</strong>, use Play Sequence, Pause Sequence or Set Sequence Frame when gameplay needs direct control.

For a character with several facings, assign each direction’s artwork in a directional animation. Test right, left, up and down against an obvious landmark. Use an angle offset for a consistently rotated set and hysteresis if a diagonal input flickers between two neighboring directions.
