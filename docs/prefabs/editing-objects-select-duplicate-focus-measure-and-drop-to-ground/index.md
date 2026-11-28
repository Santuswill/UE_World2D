---
title: "Editing Objects: Select, Duplicate, Focus, Measure & Drop to Ground"
chapter: 2
order: 5
section: "2.5"
permalink: /prefabs/editing-objects-select-duplicate-focus-measure-and-drop-to-ground/
---

Use the <strong class="w2d">Prefab Editor</strong> viewport and <strong class="w2d">World2D Outliner</strong> to arrange objects and measure gaps in scene units. Select the object in the Outliner or viewport. Give the viewport keyboard focus before using its shortcuts.

| Task | Control | Result |
| --- | --- | --- |
| Center on the selection | <kbd>F</kbd> | Moves the view to the selection at the current zoom. |
| Fit the selection on screen | <kbd>Shift+F</kbd> | Centers the selection and adjusts zoom to fit its bounds. |
| Duplicate a placement | <kbd>Ctrl+D</kbd> | Creates a copy with a numbered label. Move the copy to its new position. |
| Check the gap between two edges | Hold <kbd>M</kbd>, then drag between the edges | Shows the line length and its horizontal and vertical spans. Hold <kbd>Shift</kbd> while dragging to constrain the measurement to one axis. |
| Place an object on a ledge | In a side-view Prefab, select the object above the ledge and press <kbd>End</kbd> | Drops the object onto eligible support below it. A visual without collision can use its draw bounds for the drop. |

For a platform placement, turn on <strong class="w2d">Collision Shapes</strong>, position the object above the intended support, then press <kbd>End</kbd>. Zoom in on the contact point to check which surface the object landed on.

<p class="illustration" id="fig-3.5-01" lang="zh-CN"><code class="figure-id">FIG-3.5-01</code> （建议配图：并排显示 M 测量一段平台和 End 落地后的接触点，保留视口坐标。）</p>
