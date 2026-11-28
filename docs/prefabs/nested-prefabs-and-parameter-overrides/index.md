---
title: "Nested Prefabs & Parameter Overrides"
chapter: 3
order: 11
section: "3.11"
permalink: /prefabs/nested-prefabs-and-parameter-overrides/
---

Make a reusable room corner as its own <strong class="w2d">Prefab</strong>, then add it to the parent as a Prefab object. Set the child asset and position the placement. To vary an interior object, expose a parameter on the child and compile it first.

Select the nested placement in the parent and change that parameter. Add a second copy and leave its override empty. Edit the child’s default and compare the two copies. The copy with an explicit override keeps its local choice.
