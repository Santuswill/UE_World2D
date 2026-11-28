---
title: "Perception Diagnostics"
chapter: 11
order: 4
section: "11.4"
permalink: /ai-perception/visualizing-senses-and-diagnosing-missed-detections/
---

Use the runtime overlays to compare the visible character, its actual facing and the listener’s detection record.

<h2 id="diagnose-a-missed-detection">Diagnose a missed detection</h2>

In Play, run <code>w2d.Perception.Show.Sight 1</code> for facing and range, <code>w2d.Perception.Show.Hearing 1</code> for sound and <code>w2d.Perception.Show.Targets 1</code> for current and remembered targets. Use <code>w2d.Perception.Show.Occlusion 1</code> when a wall gives an unexpected result.

If nobody is detected, first check the listener and stimulus planes, enabled senses and faction filters. If detection is late only in a crowded scene, use <code>w2d.Perception.Info.Stats</code> to inspect pending work and scan time. Turn each overlay off with 0 when finished.

<p class="illustration" id="fig-7.8-01" lang="zh-CN"><code class="figure-id">FIG-7.8-01</code> （建议配图：在 PIE 中显示一个守卫的感知调试扇形、朝向和被识别的目标。）</p>
