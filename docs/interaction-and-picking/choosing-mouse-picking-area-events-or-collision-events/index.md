---
title: "Picking, Area Detection & Collision"
chapter: 7
order: 1
section: "7.1"
permalink: /interaction-and-picking/choosing-mouse-picking-area-events-or-collision-events/
---

Choose the interaction mechanism from what should cause the event.

<h2 id="choose-an-interaction-event">Choose an interaction event</h2>

| When gameplay should react | Setup | Event to handle |
| --- | --- | --- |
| The pointer lands on artwork | Configure a Sprite selection shape or paint an ImageRegion under its source Image. | Mouse enter, leave or click on the region. |
| A character crosses a named zone | Place a ShapeArea or PaintedArea. Enable area detection on the entering body. | Area entered, stayed or left. |
| Two physical shapes touch | Set collision profiles and channel responses on the bodies. | Begin/end overlap for shared space or a blocking hit for a sweep. |

A chest can use an area to show an interaction prompt and an input action to open it. A painted drawer handle can open its panel on click.
