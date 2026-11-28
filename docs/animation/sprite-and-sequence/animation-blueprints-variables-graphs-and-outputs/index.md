---
title: "Animation Blueprints: Variables, Graphs & Outputs"
chapter: 8
order: 7
section: "8.2.5"
permalink: /animation/sprite-and-sequence/animation-blueprints-variables-graphs-and-outputs/
---

Create a World2D <strong class="w2d">Animation Blueprint</strong> and open its animation graph. Start with a single Play node connected to Output. Compile it and assign its <strong class="w2d">Animation Class</strong> to the World2D component in Animation Blueprint mode. This gives you a working pose before you add conditions.

Add a numeric speed or Boolean movement variable and use it to choose idle or walk. Update the value from the owning <strong class="ue">Actor</strong>’s actual movement. When a variable type changes, compile and follow the diagnostic to the affected pin or connection. Replace an incompatible input with one of the required type.

<p class="illustration" id="fig-8.2.5-01" lang="zh-CN"><code class="figure-id">FIG-8.2.5-01</code> （建议配图：显示最小的 Play → Output 动画图和组件 Details 中使用该 Animation Class 的位置。）</p>
