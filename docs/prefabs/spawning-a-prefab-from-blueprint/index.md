---
title: "Spawning a Prefab from Blueprint"
chapter: 2
order: 7
section: "2.7"
permalink: /prefabs/spawning-a-prefab-from-blueprint/
---

In the controller’s <strong class="ue">BeginPlay</strong>, call Spawn World 2D <strong class="w2d">Prefab</strong>. Choose the Prefab asset, supply a world origin and leave scale at 1 for a first test. Promote the return value to a variable if later code will open a door or read a Route.

Enter Play once and count the instances before troubleshooting duplicated art. If an identical Prefab is already placed in the level, it can appear on top of the one spawned by the controller.

<p class="illustration" id="fig-3.7-01" lang="zh-CN"><code class="figure-id">FIG-3.7-01</code> （建议配图：展示控制器 BeginPlay 到 Spawn World 2D Prefab 和保存返回实例的接线。）</p>

If you followed Getting Started, inspect the existing BeginPlay node on BP_FirstSceneController. Reuse that spawn when testing changes to <code class="name">PF_FirstScene</code>. A second spawn would put another copy at the same origin.
