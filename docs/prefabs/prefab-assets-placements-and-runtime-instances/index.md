---
title: "Prefab Assets & Instances"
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

In the <strong class="ue">Content Browser</strong>, right-click an empty spot and choose <strong class="w2d">World2D</strong> → <strong class="w2d">World2D Prefab</strong>. Name the asset, open it, then use <strong class="w2d">World2D Outliner</strong> → <strong class="w2d">New Object</strong> to add its contents. Save the asset before spawning it.

## Spawn and keep the instance

1. Open the controller’s <strong class="ue">Event Graph</strong>. From <strong class="ue">Event BeginPlay</strong>, add <strong class="w2d">Spawn World 2D Prefab</strong> and select the Prefab in <strong class="w2d">Asset</strong>.
2. Set <strong class="w2d">Origin</strong> to the world position where the Prefab’s pivot should land. Set <strong class="w2d">Scale</strong> to `1.0` for the authored size. Scale must be positive.
3. Promote <strong class="ue">Return Value</strong> to a variable such as `RoomInstance`. Check <strong class="ue">Is Valid</strong> before binding to events or querying objects on that instance.

Each call creates another room. If two copies overlap, check whether the level already contains a placement or another Blueprint calls the spawn node at the same origin. If a child Actor needs a value in its Construction Script, use [Spawn Prefab With Parameters]({{ '/prefabs/public-parameters-and-per-instance-overrides/' | relative_url }}).

<p class="illustration" id="fig-3.7-01" lang="zh-CN"><code class="figure-id">FIG-3.7-01</code> （建议配图：展示控制器 BeginPlay 到 Spawn World 2D Prefab 和保存返回实例的接线。）</p>
