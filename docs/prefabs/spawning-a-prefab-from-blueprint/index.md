---
title: "Spawning a Prefab from Blueprint"
chapter: 2
order: 7
section: "2.7"
permalink: /prefabs/spawning-a-prefab-from-blueprint/
---

<strong class="w2d">Spawn World 2D Prefab</strong> creates an independent copy of a Prefab in the current level. Call it in the Blueprint that owns the room’s lifetime, such as a Player Controller that creates the room on <strong class="ue">Event BeginPlay</strong>.

## Spawn and keep the instance

1. Open the controller’s <strong class="ue">Event Graph</strong>. From <strong class="ue">Event BeginPlay</strong>, add <strong class="w2d">Spawn World 2D Prefab</strong> and select the Prefab in <strong class="w2d">Asset</strong>.
2. Set <strong class="w2d">Origin</strong> to the world position where the Prefab’s pivot should land. Set <strong class="w2d">Scale</strong> to `1.0` for the authored size. Scale must be positive.
3. Promote <strong class="ue">Return Value</strong> to a variable such as `RoomInstance`. Check <strong class="ue">Is Valid</strong> before binding to events or querying objects on that instance.

Each call creates another room. If two copies overlap, check whether the level already contains a placement or another Blueprint calls the spawn node at the same origin. If a child Actor needs a value in its Construction Script, use [Spawn Prefab With Parameters]({{ '/prefabs/public-parameters-and-per-instance-overrides/' | relative_url }}).

<p class="illustration" id="fig-3.7-01" lang="zh-CN"><code class="figure-id">FIG-3.7-01</code> （建议配图：展示控制器 BeginPlay 到 Spawn World 2D Prefab 和保存返回实例的接线。）</p>
