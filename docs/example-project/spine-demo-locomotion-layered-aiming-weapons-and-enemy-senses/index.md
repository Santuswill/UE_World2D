---
title: "Spine Demo: Locomotion, Layered Aiming, Weapons & Enemy Senses"
chapter: 13
order: 5
section: "13.5"
permalink: /example-project/spine-demo-locomotion-layered-aiming-weapons-and-enemy-senses/
---

Open <code class="name">L_Spine</code> and <code class="name">PF_Spine</code>. Start with <code class="name">ABP_Spine_Player</code> for the movement state machine, then inspect <code class="name">BP_Spine_Player</code> for facing, aim target and weapon attachment. Follow <code class="name">BP_Spine_GunBullet</code> for the swept hit and the enemy Blueprints for patrol and detection.

Move backward while aiming at the same spot and fire several times. The locomotion, aiming arm and muzzle direction should remain consistent. Compare <code class="name">BP_Spine_Dragon</code> with <code class="name">BP_Spine_Dragon_Fly</code> to see how ground and flying enemies reach the player. Try the extraction arrow before and after clearing the enemies.

<p class="illustration" id="fig-13.5-01" lang="zh-CN"><code class="figure-id">FIG-13.5-01</code> （建议配图：截取角色边移动边瞄准的画面，保留武器朝向和敌人的视野扇形。）</p>
