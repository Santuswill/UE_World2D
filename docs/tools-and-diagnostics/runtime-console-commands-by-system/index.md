---
title: "Runtime Console Commands by System"
chapter: 12
order: 2
section: "12.2"
permalink: /tools-and-diagnostics/runtime-console-commands-by-system/
---

Open the console during Play and enter one command at a time. For a display switch, append 1 to show it and 0 to hide it. For a one-time count, run an Info command without a switch.

| What you need | Command |
| --- | --- |
| Draw bounds and picking | <code>w2d.Image.Show.Bounds 1</code> and <code>w2d.Selection.Show.Regions 1</code> |
| Active collision geometry | <code>w2d.Collision.Show.All 1</code> |
| Areas and patrol paths | <code>w2d.Area.Show.Geometry 1</code> and <code>w2d.Route.Show.Path 1</code> |
| Camera bounds and following | <code>w2d.Camera.Show.All 1</code> |
| Sight and hearing | <code>w2d.Perception.Show.All 1</code> |
| Counts for loaded instances and tiles | <code>w2d.Instance.Info.Stats</code> and <code>w2d.Tile.Info.Stats</code> |
