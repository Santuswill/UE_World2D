---
title: "Destinations, Routes & Patrols"
chapter: 10
order: 2
section: "10.2"
permalink: /navigation-and-route-following/authoring-points-routes-and-patrol-paths/
---

Author Points and Routes in a Prefab. From the agent’s Blueprint, start the request that matches the target.

<h2 id="author-points-and-bind-a-route">Author points and bind a route</h2>

In the Prefab Outliner, use <strong class="w2d">Point</strong> for one destination or <strong class="w2d">Route</strong> for an ordered path. Select a Route, open <strong class="w2d">Edit Route</strong>, and place its points along reachable ground. The points are local to the Route, so moving the Route moves the entire path.

On the patrol Actor, expose a Route reference and assign it in the Actor’s Prefab placement. In Play, resolve the reference against the running instance. Use `w2d.Route.Show.Path 1` to check the positions against the floor.

<p class="illustration" id="fig-6.2-01" lang="zh-CN"><code class="figure-id">FIG-6.2-01</code> （建议配图：在 Prefab 里选中 Route，标出节点顺序以及巡逻 Actor 绑定 Route 引用的位置。）</p>

<h2 id="move-to-a-location-or-actor">Move to a location or Actor</h2>

Use World2D AI Move To when the destination is a world location or another <strong class="ue">Actor</strong>. Use World2D AI Move To 2D when you already have a plane-space position. Supply the moving agent and an acceptance radius that makes sense for its size.

Send the request once when the destination changes. Use the success and failure outputs to decide what happens next. For a chase, pass the target Actor so the move can track it. Reissuing the request every Tick can replace the task before it finishes.

<h2 id="choose-route-traversal">Choose route traversal</h2>

Call <strong class="w2d">World2D Move Along Route</strong> from the agent’s Blueprint with a resolved Route reference.

| Traversal | What happens at the endpoint |
| --- | --- |
| Once | The request finishes after the final point. |
| Loop | Traversal continues at the opposite end. |
| Ping-Pong | The agent reverses direction along the same path. |

Bind <strong class="w2d">On Point Reached</strong> to react to an intermediate stop. <strong class="w2d">Wait Time</strong> applies at a traversal endpoint. With three points in an L, watch the return trip to check whether you want a loop or a reversal.

<h2 id="choose-where-to-join-a-route">Choose where to join a route</h2>

On the route request, choose the start mode according to where the agent should join the path.

| Start Mode | Entry position | Example |
| --- | --- | --- |
| Specified Index | An authored node selected by zero-based <strong class="w2d">Start Index</strong> | A patrol that always enters at the gate uses index 0. |
| Nearest Point | The closest existing route node | Resume at the nearest designated patrol stop. |
| Nearest Position | The nearest position along a route segment | Rejoin midway between two distant stops after a chase. |

<figure class="guide-figure">
  <a href="{{ '/assets/images/concepts/route-entry.png' | relative_url }}"><img src="{{ '/assets/images/concepts/route-entry.png' | relative_url }}" alt="Two routes with identical endpoints. One guard joins at the nearest node, the other joins halfway along the segment." width="592" height="205" loading="lazy"></a>
  <figcaption>Both guards start in the same place. The entry mode changes where each one rejoins the patrol.</figcaption>
</figure>
