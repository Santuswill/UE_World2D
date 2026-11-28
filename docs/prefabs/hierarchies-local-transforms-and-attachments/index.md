---
title: "Hierarchies, Local Transforms & Attachments"
chapter: 2
order: 4
section: "2.4"
permalink: /prefabs/hierarchies-local-transforms-and-attachments/
---

Attach an object to a parent to make it follow that parent’s movement, rotation and scale. A <strong class="w2d">Group</strong> gives several objects a common origin. A <strong class="w2d">socket</strong> lets a child follow a named point on its parent, such as a hand on an animated character.

## Attach to a parent

1. In the <strong class="w2d">Prefab Editor</strong> → <strong class="w2d">World2D Outliner</strong>, right-click the child, choose <strong class="w2d">Attach To</strong>, then choose the parent. The child keeps its current placement and appears indented under the parent.
2. Select the child. In <strong class="ue">Details</strong> → <strong class="w2d">Transform</strong>, set <strong class="w2d">Location</strong>, <strong class="w2d">Angle</strong> and <strong class="w2d">Scale</strong> relative to its parent. For a root object, these values are relative to the Prefab origin.
3. Move the parent in the viewport. Its children follow together. To make a child independent, right-click its row and choose <strong class="w2d">Move to Prefab Root</strong>. A bound image region must stay with its source image.

## Attach to a socket

Attach the item to the object that supplies the socket. On the child, open <strong class="ue">Details</strong> → <strong class="w2d">Hierarchy</strong> → <strong class="w2d">Attach Socket Name</strong> and choose the socket. Set the child’s local location to zero to align its origin with the socket, then adjust the offset to fit. With <strong class="w2d">None</strong> selected, the offset is measured from the parent origin.

<p class="illustration" id="fig-3.4-01" lang="zh-CN"><code class="figure-id">FIG-3.4-01</code> （建议配图：显示一个父对象、两个子对象的 Outliner 层级，选中子项并标出局部 Transform。）</p>
