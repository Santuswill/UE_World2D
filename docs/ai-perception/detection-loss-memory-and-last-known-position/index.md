---
title: "Detection, Loss, Memory & Last Known Position"
chapter: 11
order: 5
section: "11.5"
permalink: /ai-perception/detection-loss-memory-and-last-known-position/
---

Current detection and memory answer different questions. When the guard sees the player, store the last known position. When all senses lose the player, start a search at that stored point. Memory Time controls how long a lost target can remain known. Set it to zero if losing the last sense should also forget the target immediately.

Let the player step behind a wall and move elsewhere silently. The search should still point at the last successful observation. Read Get <strong class="ue">Actor</strong> Perception to see individual sense records. Handle On Target Forgotten when you want to discard the search target entirely.
