---
title: "Diagnosing Missed Clicks, UI Blocking & Missing Highlights"
chapter: 10
order: 10
section: "10.10"
permalink: /interaction-and-picking/diagnosing-missed-clicks-ui-blocking-and-missing-highlights/
---

If clicks fail, temporarily log enter, leave and click separately. No enter usually points to geometry, disabled interaction, draw order or a hit-testable UI element above the scene. Enter followed by leave before release can explain a missing click.

Inspect the topmost widget under the pointer. A decorative HUD panel can let pointer events through while its actual buttons still receive clicks. If a correctly clicked region has no highlight, inspect Highlight On Hover, the highlight style and any per-instance override.

<p class="illustration" id="fig-10.10-01" lang="zh-CN"><code class="figure-id">FIG-10.10-01</code> （建议配图：对照区域轮廓、Highlight On Hover 和遮住场景的 HUD 面板 Hit Test 设置。）</p>
