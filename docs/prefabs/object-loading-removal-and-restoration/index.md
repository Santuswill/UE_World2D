---
title: "Object Loading, Removal & Restoration"
chapter: 2
order: 12
section: "2.12"
permalink: /prefabs/object-loading-removal-and-restoration/
---

A distance-managed Prefab object can leave memory and load again as the camera moves. A removed object stays absent in that instance until gameplay restores it. Choose the operation according to what should happen when the player returns.

| What should happen? | Where to configure it | How to use it |
| --- | --- | --- |
| Scenery loads near the view | Select a supported placement in <strong class="ue">Designer</strong> → <strong class="ue">Details</strong> → <strong class="w2d">Instances</strong> | Choose an <strong class="w2d">Instance Policy</strong>. Set <strong class="w2d">Instance Bounds Half Extent</strong> to cover its visible content. <strong class="w2d">None</strong> creates the object immediately. Configure named policies in <strong class="w2d">Project Settings</strong> → <strong class="w2d">Plugins</strong> → <strong class="w2d">World2D</strong> → <strong class="w2d">Instances</strong>. |
| A switch turns a gate off and on | In the switch Blueprint, use the gate’s instance-bound reference | Call <strong class="w2d">Set Referenced Prefab Object Enabled</strong> with false or true. An inactive ancestor also keeps the gate inactive. |
| A collected pickup stays gone | In the pickup handler, use the pickup’s instance-bound reference | Call <strong class="w2d">Set Referenced Prefab Object Removed</strong> with <strong class="w2d">Removed</strong> set to true. The removal survives distance unloading and reloading. |

## Restore or inspect a missing object

Call <strong class="w2d">Get Prefab Object Removal State</strong> with the reference. <strong class="w2d">Available</strong> means the object exists logically, even if its Actor is unloaded. <strong class="w2d">Removed</strong> means the object has its own removal mark. <strong class="w2d">Removed by Ancestor</strong> means a parent suppresses the branch.

To bring a pickup back, call <strong class="w2d">Set Referenced Prefab Object Removed</strong> with false on the marked object. Clear any removal mark on its ancestors as well. If you need to find a removed object again by ID, set the query’s <strong class="w2d">Removal Filter</strong> to <strong class="w2d">Include Removed</strong>. Resolve the Actor again after loading before sending it a message.
