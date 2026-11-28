---
title: "State Machines: Grounded, Airborne & Death"
chapter: 8
order: 17
section: "8.3.5"
permalink: /animation/spine/state-machines-grounded-airborne-and-death/
---

Use a grounded state for the locomotion blend and an airborne state for jump or fall. Drive the transition from the movement body’s grounded state. Keep the collision root as the position reference when the artwork changes pose.

Give death a transition with priority over locomotion. Play a non-looping death clip and leave the state active so the final pose remains visible. Gate attacks and movement in gameplay too. Test death while standing, in midair and during a shot to catch a competing upper track.

<p class="illustration" id="fig-8.3.5-01" lang="zh-CN"><code class="figure-id">FIG-8.3.5-01</code> （建议配图：展示 Grounded、Airborne 和 Death 三个状态及 Death 的非循环设置。）</p>
