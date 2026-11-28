---
title: "Light Receivers, Shadows & Glow"
chapter: 9
order: 3
section: "9.3"
permalink: /lighting/light-receivers-filters-and-emissive-response/
---

Inspect the light, the object casting the shadow and the surface receiving it. Each controls a different part of the result.

<h2 id="filter-receivers-and-set-emissive-response">Filter receivers and set emissive response</h2>

Check Receive Lighting on the receiver and the effective response of its layer. The light’s channels and affected layers must allow it to reach that receiver. Use Global Multiplier and Local Light Multiplier to change how strongly an object responds to each source.

A neon sign can add emissive color to its own artwork even when the room is dark. Add a local light as well if the sign should illuminate a nearby wall. Test with the sign and wall side by side so you can distinguish self-lit pixels from light reaching another object.

<h2 id="adjust-shadow-edges-and-glow">Adjust shadow edges and glow</h2>

Give the occluder geometry that can cast shadows, enable shadows on the local light, and let the receiver receive shadows. Check the shadow channels. Put a post between a point light and a wall, then move the light sideways to see the shadow move.

A Shadow Softness of zero gives a hard edge. Increase it for a softer edge. Glow is a separate visible halo. A lantern may show a halo even when illumination is off, so turn the glow off temporarily when judging how much light reaches the floor.
