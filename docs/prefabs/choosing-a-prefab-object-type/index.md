---
title: "Choosing a Prefab Object Type"
chapter: 3
order: 3
section: "3.3"
permalink: /prefabs/choosing-a-prefab-object-type/
---

Use Image, Sprite, Sequence or Tiled Texture for scenery. Use an <strong class="ue">Actor</strong> object when the object needs an Actor class, components or independent gameplay logic. An Actor may have no visible artwork. A <strong class="w2d">Tile Layer</strong> holds many grid cells under one object.

Choose a Point for one location, a Route for ordered destinations and an Area for a shape you can query or enter. A Group organizes related children. Choose a nested <strong class="w2d">Prefab</strong> for a collection you want to reuse. For example, a patrol can use one Actor bound to one Route without spawning an Actor for each waypoint.
