---
title: "Prefab Assets, Placements & Runtime Instances"
chapter: 2
order: 1
section: "2.1"
permalink: /prefabs/prefab-assets-placements-and-runtime-instances/
---

A <strong class="w2d">Prefab</strong> asset describes what a scene contains. A placement chooses where to use that asset. A runtime instance is the copy your game can query and change. Two placements can share the same layout and still have different doors open.

Open <code class="name">PF_FirstScene</code> and find Wall. Start Play and walk into it. The wall you hit belongs to the instance created by your controller. Stop Play, change the wall’s Tint in the Prefab, save and play again. The next instance starts with the new color. Later, when you need two copies with different doors or wall colors, use the per-instance overrides in this chapter.
