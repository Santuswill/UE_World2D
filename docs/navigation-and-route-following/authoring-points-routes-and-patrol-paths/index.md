---
title: "Authoring Points, Routes & Patrol Paths"
chapter: 10
order: 2
section: "10.2"
permalink: /navigation-and-route-following/authoring-points-routes-and-patrol-paths/
---

In <code class="name">PF_FirstScene</code>, place a guard beside Floor and draw three route points that it can reach. Keep the first path on open ground so a blocked move is easy to distinguish from a wrong reference.

Use a Point for a destination and a Route for an ordered series of positions. In the <strong class="w2d">Prefab</strong>, create a Route and place its points along the path the agent should follow. The points are local to the Route object. Moving the Route moves the path as a group.

Expose a Route reference on the patrol <strong class="ue">Actor</strong> and assign the Route on its Prefab placement. Resolve it from the running instance. Turn on <code>w2d.Route.Show.Path 1</code> in Play and make sure the nodes lie along the intended floor.

<p class="illustration" id="fig-6.2-01" lang="zh-CN"><code class="figure-id">FIG-6.2-01</code> （建议配图：在 Prefab 里选中 Route，标出节点顺序以及巡逻 Actor 绑定 Route 引用的位置。）</p>
