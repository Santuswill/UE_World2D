---
title: "Saving Instance State & Building Checkpoints"
chapter: 2
order: 13
section: "2.13"
permalink: /prefabs/saving-instance-state-and-building-checkpoints/
---

Capture <strong class="w2d">Prefab</strong> Instance State when the player activates a checkpoint. Store the returned state and the respawn location together. Capture an initial state at level start too, so a death before the first checkpoint has a valid destination.

On death, restore the state on the existing instance, or spawn from the captured state if that instance has gone away. Save player health or inventory separately when they live outside the Prefab. For custom <strong class="ue">Actor</strong> data, add the World2D Prefab State Provider interface to the Actor class and implement Capture Prefab Actor State and On Prefab Actor Restored. Test by collecting an item before the checkpoint and another afterward. Only the later item should return.

<p class="illustration" id="fig-3.13-01" lang="zh-CN"><code class="figure-id">FIG-3.13-01</code> （建议配图：检查点蓝图中捕获状态、保存出生点、死亡时恢复状态的两段接线。）</p>
