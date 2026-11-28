---
title: "Area Roaming"
chapter: 10
order: 3
section: "10.3"
permalink: /navigation-and-route-following/roaming-inside-a-shaped-or-painted-area/
---

Use World2D Move In Area for independent destinations inside one authored region.

<h2 id="roam-inside-an-area">Roam inside an area</h2>

Pass an Area reference to World2D Move In Area. Choose a circle or rectangle for a courtyard and a <strong class="w2d">Painted Area</strong> for an irregular space. Leave room for the agent’s whole body. A grounded agent also needs support under its candidate destinations.

Set Destination Count to 1 while testing. When the first move succeeds, use 0 for ongoing roaming. Min Travel Distance prevents very short hops, but too large a value can rule out every candidate. Use On Destination Reached to play an idle animation between moves.
