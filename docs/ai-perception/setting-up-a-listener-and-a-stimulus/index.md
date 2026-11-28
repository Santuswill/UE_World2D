---
title: "Setting Up a Listener and a Stimulus"
chapter: 11
order: 1
section: "11.1"
permalink: /ai-perception/setting-up-a-listener-and-a-stimulus/
---

Add World2D Perception to the guard that needs to notice things. Add World2D Perception Stimulus to the player it should notice. Choose the same plane. In the guard’s Sense Configs add Sight, then give the player an enabled sight stimulus with visible strength.

Start with the player near the guard, in front of it, with no obstacle between them. Print the other <strong class="ue">Actor</strong>’s name from On Target Detected. Once this simple pair works, add a wall, change the range or add hearing one change at a time.

<p class="illustration" id="fig-7.1-01" lang="zh-CN"><code class="figure-id">FIG-7.1-01</code> （建议配图：左右展示守卫的 Sight 监听配置和玩家的 Sight 刺激配置，保留 Plane 和启用状态。）</p>
