---
title: "Prefab Assets, Placements & Runtime Instances"
chapter: 3
order: 1
section: "3.1"
permalink: /prefabs/prefab-assets-placements-and-runtime-instances/
---

A <strong class="w2d">Prefab</strong> asset describes what a scene contains. A placement chooses where to use that asset. A runtime instance is the copy your game can query and change. Two placements can share the same layout and still have different doors open.

Create a small Prefab with a floor and a door. Spawn it twice at different origins and keep both returned instances. Disable the door on just the second instance. When you reopen the source asset, its original door should still be enabled.
