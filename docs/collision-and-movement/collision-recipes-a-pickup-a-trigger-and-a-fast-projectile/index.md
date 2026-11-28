---
title: "Collision Recipes: A Pickup, a Trigger & a Fast Projectile"
chapter: 5
order: 10
section: "5.10"
permalink: /collision-and-movement/collision-recipes-a-pickup-a-trigger-and-a-fast-projectile/
---

Pickup: set the heart to overlap the player. On Begin Overlap, check the other <strong class="ue">Actor</strong>, apply health once and remove the pickup after a successful collection. Trigger: handle both enter and leave so the interaction prompt disappears when the player walks away.

Projectile: give the bullet a collision root, set a blocking response for targets and sweep its movement. On Block, check the target, apply damage and remove the bullet. For a piercing design, track which targets already took damage and choose a detection method that covers the intended speed and target thickness.

<p class="illustration" id="fig-5.10-01" lang="zh-CN"><code class="figure-id">FIG-5.10-01</code> （建议配图：并列展示红心 On Begin Overlap 和单发子弹 On Block，各保留过滤目标与结算的接线。）</p>
