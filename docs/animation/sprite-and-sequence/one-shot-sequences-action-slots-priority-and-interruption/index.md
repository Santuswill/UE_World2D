---
title: "One-Shot Sequences: Action Slots, Priority & Interruption"
chapter: 8
order: 9
section: "8.2.7"
permalink: /animation/sprite-and-sequence/one-shot-sequences-action-slots-priority-and-interruption/
---

Place an <strong class="w2d">Action Slot</strong> on the graph path between the base animation and Output. Give it a name, such as Default. On the component, call Play Sequence As Action with a nonempty Sequence and the same slot. Check the returned result when another action may already be playing.

For example, let a hurt reaction interrupt an attack by giving it higher priority. A lower-priority request cannot interrupt the current action. Bind On Action Ended when gameplay cares about completion or interruption. When the slot clears, the base graph supplies the picture again.

<p class="illustration" id="fig-8.2.7-01" lang="zh-CN"><code class="figure-id">FIG-8.2.7-01</code> （建议配图：左侧显示基础播放经过 Action Slot 接 Output，右侧显示调用节点上的 Slot 和 Priority。）</p>
