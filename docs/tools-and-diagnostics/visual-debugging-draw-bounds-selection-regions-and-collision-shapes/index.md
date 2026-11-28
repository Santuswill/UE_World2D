---
title: "Viewport Overlays & Runtime Commands"
chapter: 12
order: 1
section: "12.1"
permalink: /tools-and-diagnostics/visual-debugging-draw-bounds-selection-regions-and-collision-shapes/
---

Choose an overlay according to the shape you need to inspect. Compare the authored shape in Designer with its live counterpart in Play.

<h2 id="inspect-draw-picking-and-collision-bounds">Inspect draw, picking and collision bounds</h2>

Use <strong class="w2d">Draw Bounds</strong> to see the rectangle the artwork occupies. Use <strong class="w2d">Selection Region</strong> for pointer targets and <strong class="w2d">Collision Shapes</strong> for physical contacts. A wide picture can have a narrow base for collision and a different shape for picking.

In the <strong class="w2d">Prefab</strong>, turn the overlays on one at a time and then together. Select an object to distinguish its selection frame from those overlays. In Play, compare the same object with the image, selection and collision debug commands in <a href="{{ '/tools-and-diagnostics/visual-debugging-draw-bounds-selection-regions-and-collision-shapes/' | relative_url }}#look-up-a-console-command">12.1 · Look up a console command</a>.

<h2 id="look-up-a-console-command">Look up a console command</h2>

Open the console during Play and enter one command at a time. For a display switch, append 1 to show it and 0 to hide it. For a one-time count, run an Info command without a switch.

| What you need | Command |
| --- | --- |
| Draw bounds and picking | <code>w2d.Image.Show.Bounds 1</code> and <code>w2d.Selection.Show.Regions 1</code> |
| Active collision geometry | <code>w2d.Collision.Show.All 1</code> |
| Areas and patrol paths | <code>w2d.Area.Show.Geometry 1</code> and <code>w2d.Route.Show.Path 1</code> |
| Camera bounds and following | <code>w2d.Camera.Show.All 1</code> |
| Sight and hearing | <code>w2d.Perception.Show.All 1</code> |
| Counts for loaded instances and tiles | <code>w2d.Instance.Info.Stats</code> and <code>w2d.Tile.Info.Stats</code> |
