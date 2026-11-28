---
title: "Route Entry: Specified Index, Nearest Point & Nearest Position"
chapter: 10
order: 5
section: "10.5"
permalink: /navigation-and-route-following/route-entry-specified-index-nearest-point-and-nearest-position/
---

Specified Index sends the agent to an authored node. Start Index is zero-based, so 0 means the first point. Nearest Point chooses the closest existing node. Nearest Position can choose a position between two nodes on the route.

Put two patrol nodes far apart and let the guard finish a chase halfway between them. Resume with Nearest Position to rejoin the segment near the guard. Use Specified Index instead for a scripted entrance where every patrol must start at the gate.

<figure class="guide-figure">
  <a href="{{ '/assets/images/concepts/route-entry.png' | relative_url }}"><img src="{{ '/assets/images/concepts/route-entry.png' | relative_url }}" alt="Two routes with identical endpoints. One guard joins at the nearest node, the other joins halfway along the segment." width="592" height="205" loading="lazy"></a>
  <figcaption>Both guards start in the same place. The entry mode changes where each one rejoins the patrol.</figcaption>
</figure>
