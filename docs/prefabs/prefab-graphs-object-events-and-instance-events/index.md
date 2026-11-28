---
title: "Prefab Graphs, Object Events & Instance Events"
chapter: 2
order: 10
section: "2.10"
permalink: /prefabs/prefab-graphs-object-events-and-instance-events/
---

A Prefab graph handles gameplay inside each copy of a layout. Use an object event for a particular trigger, an instance delegate for every matching trigger in one room, or a named signal to tell another Blueprint what happened.

## Handle one exit area

1. Open the Prefab in <strong class="ue">Designer</strong>. Right-click the exit area in the <strong class="w2d">World2D Outliner</strong>, choose <strong class="w2d">Add Event</strong> → <strong class="w2d">AreaEntered</strong>. The editor creates or opens the handler for that object in <strong class="ue">Graph</strong>.
2. Read the event’s Actor and check that it is the player. From that branch call <strong class="w2d">Send Prefab Event</strong> with <strong class="w2d">Signal</strong> set to `ExitReached`. Use <strong class="w2d">Data</strong> if the listener needs extra information, such as the destination.
3. <strong class="ue">Compile</strong> and save. In the controller Blueprint, drag from the spawned room instance and choose <strong class="w2d">Bind Event to On Prefab Event</strong>. In the bound event, check <strong class="w2d">Signal</strong> and handle `ExitReached` there.

## Listen to every area in a room

From the instance reference, bind to <strong class="w2d">On Area Entered</strong>. Use the event’s <strong class="w2d">Area</strong> reference to identify the source, or read its metadata to handle several exits with one function. If the handler never fires, check [area detection on the entering body]({{ '/interaction-and-picking/area-enter-stay-and-leave-reference-point-or-collision-shape/' | relative_url }}).

<p class="illustration" id="fig-3.10-01" lang="zh-CN"><code class="figure-id">FIG-3.10-01</code> （建议配图：展示一个具体区域的事件和实例级监听事件，标出事件提供的源对象。）</p>
