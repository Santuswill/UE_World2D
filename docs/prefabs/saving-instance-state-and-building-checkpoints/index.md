---
title: "Saving Instance State & Building Checkpoints"
chapter: 2
order: 13
section: "2.13"
permalink: /prefabs/saving-instance-state-and-building-checkpoints/
---

A Prefab checkpoint records the state of one root placement, including removed objects, enabled overrides and instance parameters. Store the player’s respawn transform alongside it. Player health and inventory belong in the checkpoint separately if another Actor owns them.

## Capture a checkpoint

In the controller or checkpoint Blueprint, keep the root Prefab instance reference. On checkpoint activation, call <strong class="w2d">Capture Prefab Instance State</strong> on that instance. When it returns true, store the <strong class="w2d">State</strong> output and the player’s respawn transform. Capture an initial checkpoint after the first spawn if the player can die before reaching a checkpoint.

## Restore the room

| What exists when loading? | What to call |
| --- | --- |
| The same root placement, already built | With a valid checkpoint for that placement, call <strong class="w2d">Clear Prefab Objects</strong> on the root, then <strong class="w2d">Restore Prefab Instance State</strong> with the saved state. Clearing its contents keeps the root Actor. |
| A placed root waiting for a saved game | On the placed instance, enable <strong class="w2d">Defer Initial Build</strong> before Play. When the save is ready, call <strong class="w2d">Restore Prefab Instance State</strong>. It requires the matching asset and placement ID. |
| A dynamically spawned root that no longer exists | Call <strong class="w2d">Spawn World 2D Prefab From State</strong> and keep its return value as the current room instance. The saved placement ID must be free. |

After a successful restore, move the player to the checkpoint transform. To preserve a child Actor’s custom state, add <strong class="w2d">World2D Prefab State Provider</strong> under the Actor Blueprint’s <strong class="ue">Class Settings</strong> → <strong class="ue">Implemented Interfaces</strong>. Return its gameplay struct from <strong class="w2d">Capture Prefab Actor State</strong> and apply the restored data in <strong class="w2d">On Prefab Actor Restored</strong>.

To verify the checkpoint, collect one pickup, activate the checkpoint, then collect a second pickup and respawn. The first pickup should stay collected and the second should return. The [platformer example]({{ '/example-project/platformer-tile-collision-gravity-flight-and-checkpoints/' | relative_url }}) includes a playable checkpoint.

<p class="illustration" id="fig-3.13-01" lang="zh-CN"><code class="figure-id">FIG-3.13-01</code> （建议配图：检查点蓝图中捕获状态、保存出生点、死亡时恢复状态的两段接线。）</p>
