---
title: "Platformer"
chapter: 13
order: 2
section: "13.2"
permalink: /example-project/platformer-tile-collision-gravity-flight-and-checkpoints/
---

Inspect the platformer to trace tile collision, player movement and checkpoint restoration in a side-view level.

<h2 id="inspect-platforms-flight-and-checkpoints">Inspect platforms, flight and checkpoints</h2>

Open `Content/Levels/Platformer/L_Platformer`.

| To inspect | Open | What to look for |
| --- | --- | --- |
| Platforms and patrol paths | `PF_Platformer` | Inspect tile collision and follow the guard’s authored Route. |
| Movement and flight | `BP_Platformer_Player` | Jump, then hold Shift to rise while jetpack fuel lasts. |
| Restore a checkpoint | `BP_Plat_Checkpoint` | Activate it, collect another coin and die. Compare the restored coins with their state at the checkpoint. |

Play through a question block and approach the treasure at the end to see its interaction prompt.

<p class="illustration" id="fig-13.2-01" lang="zh-CN"><code class="figure-id">FIG-13.2-01</code> （建议配图：截取玩家刚激活检查点的画面，保留附近可用于验证恢复状态的金币。）</p>
