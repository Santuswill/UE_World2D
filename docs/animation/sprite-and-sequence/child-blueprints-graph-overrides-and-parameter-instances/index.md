---
title: "Child Blueprints, Graph Overrides & Parameter Instances"
chapter: 8
order: 10
section: "8.2.8"
permalink: /animation/sprite-and-sequence/child-blueprints-graph-overrides-and-parameter-instances/
---

Use a child <strong class="w2d">Animation Blueprint</strong> when a character shares its parent’s behavior but needs an allowed graph override. Make the shared locomotion logic in the parent, compile it, then open the child and override the part that actually differs.

Use an animation configuration instance for exposed values such as an alternative animation or threshold. Choose its parent configuration or animation class and override only the needed value. Test the base and variant side by side. A new transition shared by both characters belongs in their common graph.
