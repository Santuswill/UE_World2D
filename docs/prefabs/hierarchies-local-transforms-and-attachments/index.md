---
title: "Hierarchies, Local Transforms & Attachments"
chapter: 2
order: 4
section: "2.4"
permalink: /prefabs/hierarchies-local-transforms-and-attachments/
---

Place a child under its intended parent in the Outliner. Its local transform describes its position relative to that parent. Move the parent in the viewport and check that the child follows. Keep an independently moving object outside that branch.

A socket adds a named attachment point to this arrangement. Attach a lantern to a hand socket if it must follow animation. Put a lantern under a static Group instead if it should move with a building. A small local offset after attachment is easier to tune than compensating with a world position.

<p class="illustration" id="fig-3.4-01" lang="zh-CN"><code class="figure-id">FIG-3.4-01</code> （建议配图：显示一个父对象、两个子对象的 Outliner 层级，选中子项并标出局部 Transform。）</p>
