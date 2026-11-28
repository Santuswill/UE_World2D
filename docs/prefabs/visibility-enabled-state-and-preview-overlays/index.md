---
title: "Visibility, Enabled State & Preview Overlays"
chapter: 2
order: 6
section: "2.6"
permalink: /prefabs/visibility-enabled-state-and-preview-overlays/
---

Use the Outliner eye to uncover objects while editing. Use <strong class="w2d">Enabled</strong> to control whether an object participates in the game. The viewport overlays show the separate shapes used to draw, select and collide with it.

## Set visibility and participation

| Intent | Where to set it | Effect |
| --- | --- | --- |
| See behind a branch in Designer | <strong class="w2d">World2D Outliner</strong> → <strong class="w2d">eye icon</strong> beside the row | Hides that hierarchy from the editing view. Ordinary gameplay objects keep their runtime behavior. |
| Keep a scale guide or mock character in the editor | Right-click the Outliner row → <strong class="w2d">Preview Only</strong> | Excludes that branch from the game and Play In Editor. |
| Start a gate or another branch inactive | Select it → <strong class="ue">Details</strong> → <strong class="w2d">Object</strong> → <strong class="w2d">Enabled</strong> | Disabling a parent also disables participation for its descendants. To switch it during play, call <strong class="w2d">Set Referenced Prefab Object Enabled</strong> with the object reference. |

## Inspect the shape you care about

In the <strong class="ue">Designer</strong> viewport toolbar, open <strong class="w2d">Show</strong> → <strong class="w2d">Draw Bounds</strong> for the full drawing rectangle, including transparent pixels. Choose <strong class="w2d">Show</strong> → <strong class="w2d">Selection Region</strong> to see what the pointer can pick. Toggle <strong class="w2d">Collision Shapes</strong> directly on the toolbar to inspect physical geometry.

For example, if a transparent corner of a sprite blocks movement, enable <strong class="w2d">Collision Shapes</strong> and compare the collision outline with <strong class="w2d">Draw Bounds</strong>. If the problem occurs only when clicking the corner, inspect <strong class="w2d">Selection Region</strong> instead.
