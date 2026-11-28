---
title: "Performance Statistics & Captures"
chapter: 12
order: 2
section: "12.2"
permalink: /tools-and-diagnostics/performance-statistics-and-captures/
---

Measure a repeatable camera move or gameplay event with the runtime counters and a timed capture.

<h2 id="record-a-performance-capture">Record a performance capture</h2>

In Play, enter <code>w2d.Performance.Show.Stats 1</code>. Stand still to get a baseline, then repeat the camera move or enemy wave that causes the slowdown. Compare the same route at the same window size.

Run <code>w2d.Performance.Log.Capture 10</code> before a ten-second reproduction. Open the <strong class="ue">Output Log</strong> after the capture and inspect class growth, object creation and release costs, and slow frames. If counts only grow after a complete wave ends, investigate that <strong class="ue">Actor</strong>’s lifetime before changing rendering quality.

<p class="illustration" id="fig-12.3-01" lang="zh-CN"><code class="figure-id">FIG-12.3-01</code> （建议配图：显示一次性能采集的 Output Log，标出对象数量增长与慢帧信息。）</p>
