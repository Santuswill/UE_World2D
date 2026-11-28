---
title: "Troubleshooting by Symptom"
chapter: 12
order: 8
section: "12.8"
permalink: /tools-and-diagnostics/troubleshooting-by-symptom/
---

| Symptom | First check | Follow up |
| --- | --- | --- |
| A visible wall lets the player through | Inspect active shape and profile on both bodies. | <a href="{{ '/collision-and-movement/collision-on-images-sprites-sequences-tiles-and-shaped-areas/' | relative_url }}">5.3 · Collision on Images, Sprites, Sequences, Tiles &amp; Shaped Areas</a> |
| A guard reaches a route but never resumes patrol | Inspect the active request and the result of the replaced chase. | <a href="{{ '/navigation-and-route-following/request-events-cancellation-and-failure-diagnosis/' | relative_url }}">6.8 · Request Events, Cancellation &amp; Failure Diagnosis</a> |
| A click reaches the HUD but no region event fires | Check the widget hit test and region activation. | <a href="{{ '/interaction-and-picking/diagnosing-missed-clicks-ui-blocking-and-missing-highlights/' | relative_url }}">10.10 · Diagnosing Missed Clicks, UI Blocking &amp; Missing Highlights</a> |
| A character vanishes only when firing | Preview the firing clip, then inspect the Spine render diagnostics. | <a href="{{ '/animation/spine/rendering-blend-modes-and-troubleshooting/' | relative_url }}">8.3.10 · Rendering, Blend Modes &amp; Troubleshooting</a> |
| The minimap is blank | Check the view center, plane and preset against one known marker. | <a href="{{ '/cameras-and-map-views/adding-a-map-view-to-a-widget/' | relative_url }}">11.6 · Adding a Map View to a Widget</a> |
| A pickup returns after revisiting an area | Check the instance’s removed state. | <a href="{{ '/prefabs/object-loading-removal-and-restoration/' | relative_url }}">3.12 · Object Loading, Removal &amp; Restoration</a> |
