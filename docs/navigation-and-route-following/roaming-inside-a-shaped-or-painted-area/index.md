---
title: "Roaming Inside a Shaped or Painted Area"
chapter: 10
order: 6
section: "10.6"
permalink: /navigation-and-route-following/roaming-inside-a-shaped-or-painted-area/
---

Pass an Area reference to World2D Move In Area. Choose a circle or rectangle for a courtyard and a <strong class="w2d">Painted Area</strong> for an irregular space. Leave room for the agent’s whole body. A grounded agent also needs support under its candidate destinations.

Set Destination Count to 1 while testing. When the first move succeeds, use 0 for ongoing roaming. Min Travel Distance prevents very short hops, but too large a value can rule out every candidate. Use On Destination Reached to play an idle animation between moves.
