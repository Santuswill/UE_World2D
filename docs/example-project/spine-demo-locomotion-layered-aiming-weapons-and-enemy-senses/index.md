---
title: "Spine Demo"
chapter: 13
order: 5
section: "13.5"
permalink: /example-project/spine-demo-locomotion-layered-aiming-weapons-and-enemy-senses/
---

Use the Spine character to trace locomotion, aim and equipment from the animation graph through the projectile Blueprint.

<h2 id="inspect-the-player-and-enemy-blueprints">Inspect the player and enemy Blueprints</h2>

Open `Content/Levels/Spine/L_Spine` and its layout, `PF_Spine`.

| To inspect | Open | Check in Play |
| --- | --- | --- |
| Locomotion and aiming | `ABP_Spine_Player`, `BP_Spine_Player` | Hold aim on one point while walking backward. Compare the legs, aiming arm and muzzle direction. |
| Weapon and projectile | `BP_Spine_Player`, `BP_Spine_GunBullet` | Follow the weapon attachment and the swept hit while firing on the move. |
| Patrol, detection and pursuit | `BP_Spine_Dragon`, `BP_Spine_Dragon_Fly` | Compare how ground and flying enemies reach the player. Try the extraction arrow before and after clearing them. |

<div id="fig-13.5-01"></div>
