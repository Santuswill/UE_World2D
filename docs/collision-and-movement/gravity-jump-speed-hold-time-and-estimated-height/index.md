---
title: "Jumps & One-Way Platforms"
chapter: 5
order: 4
section: "5.4"
permalink: /collision-and-movement/gravity-jump-speed-hold-time-and-estimated-height/
---

On a grounded side-view Pawn, configure the jump on the movement component and the supporting surface on the platform.

<h2 id="set-jump-height-and-hold-time">Set jump height and hold time</h2>

Jump Speed sets the initial upward speed. Gravity Scale changes the acceleration pulling the character back down. With a short tap and constant downward gravity, the ideal rise is initial speed squared divided by twice the gravity magnitude. Doubling gravity at the same takeoff speed halves that rise.

In Movement → Jump, read Estimated Jump Height for tap and held jumps. Bind press to Jump and release to Stop Jumping. Use Max Jump Count of 1 for a single jump. Compare a quick tap and a long press under a height marker. A low ceiling can shorten either result.

<p class="illustration" id="fig-5.7-01" lang="zh-CN"><code class="figure-id">FIG-5.7-01</code> （建议配图：Grounded 角色的跳跃设置中标出 Jump Speed、Jump Hold Time 和 Estimated Jump Height。）</p>

<h2 id="drop-through-a-platform">Drop through a platform</h2>

On a side-view character, use the ordinary Grounded movement setup and test a one-way tile configured as described in <a href="{{ '/tiles-and-terrain/tile-collision-none-cell-and-from-source/' | relative_url }}#build-solid-and-one-way-platforms">6.5 · Build solid and one-way platforms</a>. The character can rise through the underside and land when descending onto the top. A solid floor beneath it makes the next test easy to repeat.

Bind a deliberate input, such as Down plus Jump, to Drop Through Platform. Handle that branch before the normal jump input. Test standing on the ledge and on solid ground. Dropping should release the one-way support while ordinary floors still block.
