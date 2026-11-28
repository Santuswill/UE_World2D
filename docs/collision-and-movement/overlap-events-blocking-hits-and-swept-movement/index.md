---
title: "Overlap Events, Blocking Hits & Swept Movement"
chapter: 5
order: 4
section: "5.4"
permalink: /collision-and-movement/overlap-events-blocking-hits-and-swept-movement/
---

Use On Begin Overlap and On End Overlap for a pair that spends time together, such as a player entering a pickup radius. Set the responses to overlap and enable overlap events. Filter the other object before applying the effect.

For a fast projectile that stops on its first hit, move its World2D collision root with swept movement and handle On Block. The sweep checks the path between simulation positions. Teleporting the <strong class="ue">Actor</strong> each frame can skip the path you meant to test. Try a thin target at the projectile’s highest speed.
