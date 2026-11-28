---
title: "Prefab Assets, Placements & Runtime Instances"
chapter: 2
order: 1
section: "2.1"
permalink: /prefabs/prefab-assets-placements-and-runtime-instances/
---

A <strong class="w2d">Prefab asset</strong> defines the contents of a room. A <strong class="w2d">placement</strong> specifies where to use it and which defaults to override. A <strong class="w2d">runtime instance</strong> is the Actor that owns the objects and gameplay state for that copy.

| What should change? | Where to make the change | Example |
| --- | --- | --- |
| The layout shared by all copies | In the <strong class="ue">Content Browser</strong>, double-click the Prefab asset. Edit in <strong class="ue">Designer</strong> and save. | Move a wall in the template. Newly built rooms use the new wall position. |
| The starting setup of one copy | Select the placement. Set its position and edit <strong class="w2d">Parameter Overrides</strong> for any exposed values. For a Blueprint spawn, supply the origin and parameters on the spawn nodes. | Start one room with its gate open. |
| What has happened in one room during play | In Blueprint, use the instance returned by the spawn node, or the reference to the placed instance. | Remove a collected key from this room. Other copies still contain it. |

## Create a shared layout

In the <strong class="ue">Content Browser</strong>, right-click an empty spot and choose <strong class="w2d">World2D</strong> → <strong class="w2d">World2D Prefab</strong>. Name the asset, open it, then use <strong class="w2d">World2D Outliner</strong> → <strong class="w2d">New Object</strong> to add its contents. To see the same layout twice, [spawn two instances]({{ '/prefabs/spawning-a-prefab-from-blueprint/' | relative_url }}) at different origins. Use each return value for changes to its own room.
