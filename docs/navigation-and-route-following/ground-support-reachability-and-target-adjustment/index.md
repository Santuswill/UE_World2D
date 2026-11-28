---
title: "Ground Support, Reachability & Target Adjustment"
chapter: 10
order: 7
section: "10.7"
permalink: /navigation-and-route-following/ground-support-reachability-and-target-adjustment/
---

For a grounded agent, a destination has to fit the collision body and have reachable support. A point drawn at a character’s feet is different from its collision center. Use Points Are Feet when the authored route uses foot positions.

Set a modest target adjustment distance and test one node just above a platform. Then test across a gap the agent cannot walk over. If the second request fails, inspect support along the path before raising the search budget. A larger budget cannot supply a missing floor.
