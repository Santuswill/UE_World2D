---
title: "Contacts, Triggers & Sweeps"
chapter: 5
order: 2
section: "5.2"
permalink: /collision-and-movement/overlap-events-blocking-hits-and-swept-movement/
---

Use overlap events for entry and exit, and a blocking sweep for contact along a movement path.

<h2 id="bind-contact-events">Bind contact events</h2>

Use On Begin Overlap and On End Overlap for a pair that spends time together, such as a player entering a pickup radius. Set the responses to overlap and enable overlap events. Filter the other object before applying the effect.

For a fast projectile that stops on its first hit, move its World2D collision root with swept movement and handle On Block. The sweep checks the path between simulation positions. Teleporting the <strong class="ue">Actor</strong> each frame can skip the path you meant to test. Try a thin target at the projectile’s highest speed.

<h2 id="configure-a-pickup-trigger-or-projectile">Configure a pickup, trigger or projectile</h2>

| Behavior | Configure | Handle in Blueprint |
| --- | --- | --- |
| Collect once | Pickup overlaps the player and generates overlap events. | On begin overlap, check the other Actor, apply the reward once, then mark the pickup removed. |
| Show a nearby prompt | Use an overlap volume around the interactable object. | Show the prompt on entry and clear it on exit. |
| Stop a projectile on contact | Put World2D Collision at the root, block the target channel and sweep the movement. | Handle <strong class="w2d">On Block</strong>, check the target, apply damage and remove the projectile. Test against a thin target at maximum speed. |

For a piercing projectile, track targets already hit so a second contact cannot apply the same damage twice.

## Identify the visual struck by a sweep

For a hit on a World2D image, **Break Hit Result** gives you the owning **Hit Actor**. Its native **Hit Component** can be empty. If one Actor has several hittable images, use the movement component's **On Hit** event and read **Contact → Hit → Component**, or read **Hit → Component** in **On Block** on the collision root. For a separate World2D collision shape, read **Collision Component** from the World2D hit.

<div id="fig-5.10-01"></div>
