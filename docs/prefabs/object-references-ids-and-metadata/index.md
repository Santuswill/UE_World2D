---
title: "Object References, IDs & Metadata"
chapter: 2
order: 9
section: "2.9"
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
