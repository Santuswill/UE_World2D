---
title: "Object Loading, Removal & Restoration"
chapter: 3
order: 12
section: "3.12"
permalink: /prefabs/object-loading-removal-and-restoration/
---

A managed object can leave the loaded view and later return. Keep lasting gameplay decisions on the instance. For example, record a collected item with Set Referenced <strong class="w2d">Prefab</strong> Object Removed so it stays collected when the camera revisits its original position.

Use the enabled override for a switchable gate. Use removal state for an item that has left play. To bring a removed object back, clear its removed flag on the same instance. Resolve its current <strong class="ue">Actor</strong> again before sending it a message.
