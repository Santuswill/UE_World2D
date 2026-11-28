---
title: "Frame-Specific Regions, Sockets & Notifications"
chapter: 8
order: 5
section: "8.2.3"
permalink: /animation/sprite-and-sequence/frame-specific-regions-sockets-and-notifications/
---

Open the Sequence timeline and go to the frame where something changes. Add a selection or collision region key if the outline changes, a socket key if an attachment moves, or a notify if gameplay should respond at that moment.

For a footstep, put a notify on the contact frame and listen for On Sequence Notify. Scrub the hand socket separately to check a held item. Keep the selected playback order in mind if you later remove or reorder source frames.

<p class="illustration" id="fig-8.2.3-01" lang="zh-CN"><code class="figure-id">FIG-8.2.3-01</code> （建议配图：在 Sequence 时间轴标出脚步通知和手部 socket 的关键帧。）</p>
