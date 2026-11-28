---
title: "Listeners, Stimuli & Filters"
chapter: 11
order: 1
section: "11.1"
permalink: /ai-perception/setting-up-a-listener-and-a-stimulus/
---

Put the listener on the observing Actor and the stimulus on the Actor it can detect.

<h2 id="register-a-listener-and-target">Register a listener and target</h2>

Add World2D Perception to the guard that needs to notice things. Add World2D Perception Stimulus to the player it should notice. Choose the same plane. In the guard’s Sense Configs add Sight, then give the player an enabled sight stimulus with visible strength.

Start with the player near the guard, in front of it, with no obstacle between them. Print the other <strong class="ue">Actor</strong>’s name from On Target Detected. Once this simple pair works, add a wall, change the range or add hearing one change at a time.

<p class="illustration" id="fig-7.1-01" lang="zh-CN"><code class="figure-id">FIG-7.1-01</code> （建议配图：左右展示守卫的 Sight 监听配置和玩家的 Sight 刺激配置，保留 Plane 和启用状态。）</p>

<h2 id="filter-targets-and-update-senses">Filter targets and update senses</h2>

Each sense has its own config. Put sight range and angle in Sight and hearing range in Hearing. Set shared restrictions, including target tags and faction relationships, on the listener. Make sure the target qualifies as friendly, neutral or hostile according to your chosen filters.

At runtime, read a config, change the returned value and pass it to Update Sense Config. Use Add Sense Config for a missing entry and Set Sense Enabled for a temporary change. Test by disabling hearing while leaving the player in plain sight.
