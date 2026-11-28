---
title: "Bones, Slots, Sockets & Attaching Components"
chapter: 8
order: 20
section: "8.3.8"
permalink: /animation/spine/bones-slots-sockets-and-attaching-components/
---

A bone supplies a transform. A slot determines where an attachment is drawn. A socket gives gameplay components a named attachment point, such as Muzzle. In the skeleton editor, parent the socket to the desired bone or slot, then tune its offset while the animation plays.

In the <strong class="ue">Actor</strong> <strong class="ue">Blueprint</strong>, put the child under the Spine component and use its native Parent Socket picker. Choose the entry by socket name. Compile, play a firing clip and confirm the child follows. If the picker is empty, verify that the component resolves a skeleton in its active animation mode.

<p class="illustration" id="fig-8.3.8-01" lang="zh-CN"><code class="figure-id">FIG-8.3.8-01</code> （建议配图：骨架中 Muzzle 的父级和偏移，以及子组件 Details 的 Parent Socket 下拉项。）</p>
