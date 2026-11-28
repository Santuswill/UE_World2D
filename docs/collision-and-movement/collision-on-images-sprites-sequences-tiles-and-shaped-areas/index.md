---
title: "Collision on Images, Sprites, Sequences, Tiles & Shaped Areas"
chapter: 5
order: 3
section: "5.3"
permalink: /collision-and-movement/collision-on-images-sprites-sequences-tiles-and-shaped-areas/
---

For an Image, inspect its general Collision settings. If it should use an explicit profile, turn off Use Asset Settings as needed. For a Sprite or Sequence, inspect both the source’s authored shape and the component or placement that decides whether to use it.

Tiles can supply a cell shape or inherit source geometry. A <strong class="w2d">Shaped Area</strong> can supply a collision component when its collision profile is enabled. Use <strong class="w2d">Collision Shapes</strong> in the <strong class="w2d">Prefab</strong>, then inspect the same location in Play. A selection outline alone tells you nothing about physical blocking.
