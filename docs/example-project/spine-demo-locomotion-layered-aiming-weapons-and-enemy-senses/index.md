---
title: "Spine Demo"
chapter: 13
order: 4
section: "13.4"
permalink: /example-project/spine-demo-locomotion-layered-aiming-weapons-and-enemy-senses/
---

Use the Spine character to trace locomotion, aim and equipment from the animation graph through the projectile Blueprint.

<figure class="guide-figure guide-figure--screenshot" id="fig-13.5-01">
  <a href="{{ '/assets/images/example-project/orbital-relay.png' | relative_url }}" style="width: 100%;"><img src="{{ '/assets/images/example-project/orbital-relay.png' | relative_url }}" width="1920" height="1080" style="width: 100%; height: auto;" alt="The player fires at a flying dragon beside a supply crate in Orbital Relay."></a>
</figure>

<h2 id="inspect-the-player-and-enemy-blueprints">Inspect the player and enemy Blueprints</h2>

First, [install World2D in the example project]({{ '/example-project/' | relative_url }}#set-up-the-example-project). Open `World2DDemo.uproject` from the [separate example project](https://drive.google.com/file/d/1gmHnyA4FoHrw0Kp7Idx5vbLlEB-LaM0h/view?usp=sharing). In its Content Browser, `/Game/` refers to the project’s **Content** folder. Open the map at `/Game/Levels/Spine/L_Spine` and its layout, `PF_Spine`.

| To inspect | Open | Check in Play |
| --- | --- | --- |
| Locomotion and aiming | `ABP_Spine_Player`, `BP_Spine_Player` | Hold aim on one point while walking backward. Compare the legs, aiming arm and muzzle direction. |
| Weapon and projectile | `BP_Spine_Player`, `BP_Spine_GunBullet` | Follow the weapon attachment and the swept hit while firing on the move. |
| Patrol, detection and pursuit | `BP_Spine_Dragon`, `BP_Spine_Dragon_Fly` | Compare how ground and flying enemies reach the player. Try the extraction arrow before and after clearing them. |
