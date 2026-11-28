---
title: "Nested Prefabs & Parameter Overrides"
chapter: 2
order: 11
section: "2.11"
permalink: /prefabs/nested-prefabs-and-parameter-overrides/
---

A nested Prefab places a reusable layout inside a larger one. Edit the child asset to change its shared contents. Edit the nested placement in the parent to position that copy or override a value the child exposes.

## Place a child layout

1. Open the parent asset in the <strong class="w2d">Prefab Editor</strong>. In the <strong class="w2d">World2D Outliner</strong>, use <strong class="w2d">New Object</strong> → <strong class="w2d">Prefab</strong>.
2. Select the new row. In <strong class="ue">Details</strong> → <strong class="w2d">Prefab</strong> → <strong class="w2d">Prefab Asset</strong>, choose the child asset. Parent and child must use the same <strong class="w2d">Plane</strong>. The child’s references must not lead back to the parent.
3. Set the placement’s <strong class="w2d">Transform</strong> to position the child as a unit. To move a wall within every copy, open the child asset and move the wall there.

## Change only one copy

In the child, [expose a public parameter]({{ '/prefabs/public-parameters-and-per-instance-overrides/' | relative_url }}), compile and save it. Back in the parent, select the nested row and open <strong class="ue">Details</strong> → <strong class="w2d">Parameters</strong> → <strong class="w2d">Parameter Overrides</strong>. Check the parameter and set its local value. For example, place two copies of a doorway and override the gate’s enabled state on just one. Clearing that override makes the doorway follow the child asset’s default again.
