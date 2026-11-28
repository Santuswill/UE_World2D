---
title: "Driving an Aim Target from the Mouse"
chapter: 8
order: 19
section: "8.3.7"
permalink: /animation/spine/driving-an-aim-target-from-the-mouse/
---

Convert the cursor position through the active World2D camera to a point on the character’s plane. Call Set IK Target with the exported constraint name and the world-space point. The function targets an existing IK constraint. Look up the name in the skeleton rather than guessing the name of the hand bone.

Get the muzzle’s world position, subtract it from the aim point and normalize that direction for the shot. Use the same direction for the projectile’s initial rotation and movement. Aim above, below and behind the character to test both facings.

<p class="illustration" id="fig-8.3.7-01" lang="zh-CN"><code class="figure-id">FIG-8.3.7-01</code> （建议配图：显示鼠标转世界位置并传给 Set IK Target 的节点，保留约束名。）</p>
