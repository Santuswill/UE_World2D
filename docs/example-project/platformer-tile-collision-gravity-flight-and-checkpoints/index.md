---
title: "Platformer"
chapter: 13
order: 1
section: "13.1"
permalink: /example-project/platformer-tile-collision-gravity-flight-and-checkpoints/
---

Inspect the platformer to trace tile collision, player movement and checkpoint restoration in a side-view level.

<figure class="guide-figure guide-figure--screenshot" id="fig-13.2-01">
  <a href="{{ '/assets/images/example-project/skyway.png' | relative_url }}" style="width: 100%;"><img src="{{ '/assets/images/example-project/skyway.png' | relative_url }}" width="1920" height="1080" style="width: 100%; height: auto;" alt="The player stands on a floating platform in Skyway with coins and a checkpoint flag nearby."></a>
</figure>

<h2 id="inspect-platforms-flight-and-checkpoints">Inspect platforms, flight and checkpoints</h2>

First, [install World2D in the example project]({{ '/example-project/' | relative_url }}#set-up-the-example-project). Open `World2DDemo.uproject` from the [separate example project](https://drive.google.com/file/d/1gmHnyA4FoHrw0Kp7Idx5vbLlEB-LaM0h/view?usp=sharing). In its Content Browser, `/Game/` refers to the project’s **Content** folder. Open the map at `/Game/Levels/Platformer/L_Platformer`.

| To inspect | Open | What to look for |
| --- | --- | --- |
| Platforms and patrol paths | `PF_Platformer` | Inspect tile collision and follow the guard’s authored Route. |
| Movement and flight | `BP_Platformer_Player` | Jump, then hold Shift to rise while jetpack fuel lasts. |
| Restore a checkpoint | `BP_Plat_Checkpoint` | Activate it, collect another coin and die. Compare the restored coins with their state at the checkpoint. |

Play through a question block and approach the treasure at the end to see its interaction prompt.
