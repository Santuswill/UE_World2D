---
title: "Troubleshooting by Symptom"
chapter: 12
order: 5
section: "12.5"
permalink: /tools-and-diagnostics/troubleshooting-by-symptom/
---

Start with the observed behavior and use the linked guide to inspect its owner.

<h2 id="look-up-a-symptom">Look up a symptom</h2>

| Symptom | First check | Follow up |
| --- | --- | --- |
| A visible wall lets the player through | Inspect active shape and profile on both bodies. | <a href="{{ '/collision-and-movement/setting-up-a-moving-body/' | relative_url }}#find-the-source-of-a-collision-shape">5.1 · Find the source of a collision shape</a> |
| A guard reaches a route but never resumes patrol | Inspect the active request and the result of the replaced chase. | <a href="{{ '/navigation-and-route-following/request-events-cancellation-and-failure-diagnosis/' | relative_url }}#handle-cancellation-and-failure">10.4 · Handle cancellation and failure</a> |
| A click reaches the HUD but no region event fires | Check the widget hit test and region activation. | <a href="{{ '/interaction-and-picking/selection-regions-and-hit-testing/' | relative_url }}#trace-a-missed-click-or-highlight">7.2 · Trace a missed click or highlight</a> |
| A character vanishes only when firing | Preview the firing clip, then inspect the Spine render diagnostics. | <a href="{{ '/animation/spine/bones-slots-sockets-and-attaching-components/' | relative_url }}#inspect-blend-modes-and-render-errors">8.6 · Inspect blend modes and render errors</a> |
| The minimap is blank | Check the view center, plane and preset against one known marker. | <a href="{{ '/cameras-and-map-views/adding-a-map-view-to-a-widget/' | relative_url }}#add-a-map-view">4.5 · Add a Map View</a> |
| A pickup returns after revisiting an area | Check the instance’s removed state. | <a href="{{ '/prefabs/object-loading-removal-and-restoration/' | relative_url }}">2.6 · Object Loading, Removal &amp; Restoration</a> |
