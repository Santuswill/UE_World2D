---
title: "Navigation Areas: Walkable, Blocked & Undefined Space"
chapter: 10
order: 1
section: "10.1"
permalink: /navigation-and-route-following/navigation-areas-walkable-blocked-and-undefined-space/
---

In a <strong class="w2d">Prefab</strong>, draw a <strong class="w2d">Shaped Area</strong> or <strong class="w2d">Painted Area</strong> and set Navigation Usage to Walkable. Draw a second, smaller Blocked area inside it for a pond. With area navigation enabled, the agent needs enough walkable coverage for its footprint. Space outside the walkable areas is unavailable.

Send the agent from one side of the pond to the other. If the route fails, measure the narrowest passage against the collision body plus clearance. A line that fits between two obstacles does not prove the agent fits there.
