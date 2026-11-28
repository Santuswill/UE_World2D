---
title: "Landing on and Dropping Through One-Way Platforms"
chapter: 5
order: 8
section: "5.8"
permalink: /collision-and-movement/landing-on-and-dropping-through-one-way-platforms/
---

On a side-view character, use the ordinary Grounded movement setup and test the one-way tile from <a href="{{ '/tiles-and-terrain/building-solid-ground-and-one-way-platform-tiles/' | relative_url }}">4.11 · Building Solid Ground and One-Way Platform Tiles</a>. The character can rise through the underside and land when descending onto the top. A solid floor beneath it makes the next test easy to repeat.

Bind a deliberate input, such as Down plus Jump, to Drop Through Platform. Handle that branch before the normal jump input. Test standing on the ledge and on solid ground. Dropping should release the one-way support while ordinary floors still block.
