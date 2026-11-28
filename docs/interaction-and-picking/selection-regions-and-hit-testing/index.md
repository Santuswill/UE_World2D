---
title: "Selection Regions & Hit Testing"
chapter: 10
order: 2
section: "10.2"
permalink: /interaction-and-picking/selection-regions-and-hit-testing/
---

In a Sprite or Sequence, inspect the selection region used for pointer hit testing. A rectangle works well for a large button-like target. A closer outline helps when adjacent pictures overlap or transparent corners should let clicks through.

Enable <strong class="w2d">Selection Regions</strong> in the <strong class="w2d">Prefab</strong> and move the pointer just inside and outside the outline. Compare it with <strong class="w2d">Draw Bounds</strong>. A transparent area inside the draw rectangle may still be pickable if your chosen selection shape covers it.
