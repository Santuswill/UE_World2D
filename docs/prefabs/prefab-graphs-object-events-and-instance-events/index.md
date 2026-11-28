---
title: "Prefab Graphs, Object Events & Instance Events"
chapter: 2
order: 10
section: "2.10"
permalink: /prefabs/prefab-graphs-object-events-and-instance-events/
---

Use an object event in the <strong class="w2d">Prefab</strong> Graph when a specific object has a specific job. For example, add Area Entered for the exit, check which <strong class="ue">Actor</strong> entered, and raise the level-complete event. A generic handler on the instance can instead serve every exit and read the source object’s Data.

For a signal with a game-specific meaning, use Send Prefab Event in the Prefab logic and bind to On Prefab Event on the instance. Give it a name your controller understands. Test with two different objects so you can check which instance and source reach the listener.

<p class="illustration" id="fig-3.10-01" lang="zh-CN"><code class="figure-id">FIG-3.10-01</code> （建议配图：展示一个具体区域的事件和实例级监听事件，标出事件提供的源对象。）</p>
