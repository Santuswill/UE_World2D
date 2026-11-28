---
title: "Walkable Space & Ground Support"
chapter: 10
order: 1
section: "10.1"
permalink: /navigation-and-route-following/navigation-areas-walkable-blocked-and-undefined-space/
---

Define navigable coverage in the Prefab and check it against the moving agent’s footprint.

<h2 id="define-walkable-and-blocked-space">Define walkable and blocked space</h2>

In a <strong class="w2d">Prefab</strong>, draw a <strong class="w2d">Shaped Area</strong> or <strong class="w2d">Painted Area</strong> and set Navigation Usage to Walkable. Draw a second, smaller Blocked area inside it for a pond. With area navigation enabled, the agent needs enough walkable coverage for its footprint. Space outside the walkable areas is unavailable.

Send the agent from one side of the pond to the other. If the route fails, measure the narrowest passage against the collision body plus clearance. A line that fits between two obstacles does not prove the agent fits there.

<h2 id="check-support-and-adjust-a-goal">Check support and adjust a goal</h2>

For a grounded agent, a destination has to fit the collision body and have reachable support. A point drawn at a character’s feet is different from its collision center. Use Points Are Feet when the authored route uses foot positions.

Set a modest target adjustment distance and test one node just above a platform. Then test across a gap the agent cannot walk over. If the second request fails, inspect support along the path before raising the search budget. A larger budget cannot supply a missing floor.
