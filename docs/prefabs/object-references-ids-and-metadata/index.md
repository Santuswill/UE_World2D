---
title: "Object References, Data & Events"
chapter: 2
order: 5
section: "2.5"
permalink: /prefabs/object-references-ids-and-metadata/
---

A Prefab object reference pairs an authored <strong class="w2d">Object ID</strong> with the <strong class="w2d">runtime instance</strong> that owns the object. This lets a guard find its patrol route, or a click handler read an item description, even when the level contains several copies of the same room.

## Set up the lookup

Select the object in the <strong class="w2d">Prefab Editor</strong> → <strong class="w2d">World2D Outliner</strong>. Its <strong class="w2d">Label</strong> identifies the editor row. In <strong class="ue">Details</strong> → <strong class="w2d">Data</strong>, use <strong class="w2d">Name</strong> for gameplay lookup, <strong class="w2d">Tags</strong> for filtering, and <strong class="w2d">Data</strong> for a typed payload such as an item description. Multiple objects may share a gameplay name.

## Use the reference in Blueprint

| What you have | What to do |
| --- | --- |
| A room instance and a route name | Drag from the instance and call <strong class="w2d">Get Routes</strong>. Set the name and any required tags. Use a returned Route reference for that room’s patrol. The query searches the current Prefab scope. |
| An object ID and its owning instance | Call <strong class="w2d">Get Object Reference by Id</strong> on that instance with the ID. Check success before passing the reference to another node. |
| A reference from a click or area event | Pass it to <strong class="w2d">Get Object Data</strong> for the authored struct, or <strong class="w2d">Get Object Metadata</strong> for name, tags and data together. Read the returned struct as the type assigned in Details. |
| A reference to an Actor placement | Call <strong class="w2d">Get Object Actor</strong> and check success before messaging it. A distance-managed object may currently be unloaded. |

For example, put a different description in each clickable image region’s <strong class="w2d">Data</strong>. One click handler can show the description from the event’s region reference. The getter returns a copy of the authored data.

## Handle one exit area

1. Open the Prefab in <strong class="ue">Designer</strong>. Right-click the exit area in the <strong class="w2d">World2D Outliner</strong>, choose <strong class="w2d">Add Event</strong> → <strong class="w2d">AreaEntered</strong>. The editor creates or opens the handler for that object in <strong class="ue">Graph</strong>.
2. Read the event’s Actor and check that it is the player. From that branch call <strong class="w2d">Send Prefab Event</strong> with <strong class="w2d">Signal</strong> set to `ExitReached`. Use <strong class="w2d">Data</strong> if the listener needs extra information, such as the destination.
3. <strong class="ue">Compile</strong> and save. In the controller Blueprint, drag from the spawned room instance and choose <strong class="w2d">Bind Event to On Prefab Event</strong>. In the bound event, check <strong class="w2d">Signal</strong> and handle `ExitReached` there.

## Listen to every area in a room

From the instance reference, bind to <strong class="w2d">On Area Entered</strong>. Use the event’s <strong class="w2d">Area</strong> reference to identify the source, or read its metadata to handle several exits with one function. If the handler never fires, check [area detection on the entering body]({{ '/interaction-and-picking/shaped-areas-geometry-anchors-bounds-and-infinite-rectangles/' | relative_url }}#detect-entry-stay-and-exit).

<p class="illustration" id="fig-3.10-01" lang="zh-CN"><code class="figure-id">FIG-3.10-01</code> （建议配图：展示一个具体区域的事件和实例级监听事件，标出事件提供的源对象。）</p>
