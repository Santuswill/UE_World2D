---
title: "Locomotion with Blend 1D: Forward and Backward Movement"
chapter: 8
order: 16
section: "8.3.4"
permalink: /animation/spine/locomotion-with-blend-1d-forward-and-backward-movement/
---

Open the skeleton asset’s <strong class="w2d">Blend 1D</strong> page. Create a speed axis and add samples for backward motion, idle and forward motion. Put backward speed below zero and forward speed above zero. Preview intermediate values and tune sample play rates until a planted foot stays close to the same ground point.

Feed the blend signed speed relative to the character’s facing. Moving left while looking right gives a negative value. Moving left while looking left gives a positive value. A speed magnitude alone loses this distinction. Test backing away while keeping the mouse on a fixed target.

<p class="illustration" id="fig-8.3.4-01" lang="zh-CN"><code class="figure-id">FIG-8.3.4-01</code> （建议配图：展开 Blend 1D 速度轴，标出后退、待机、前进三个样本的位置。）</p>
