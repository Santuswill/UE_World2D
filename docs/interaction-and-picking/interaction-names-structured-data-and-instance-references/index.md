---
title: "Interaction Names, Structured Data & Instance References"
chapter: 10
order: 8
section: "10.8"
permalink: /interaction-and-picking/interaction-names-structured-data-and-instance-references/
---

Interaction Name tells the receiver what kind of interaction occurred. Data carries typed fields, such as a display title, image and description. The object reference identifies the exact source inside its current <strong class="w2d">Prefab</strong> instance.

Use one struct for all objects that a single panel can display. On the event, read the data, check its struct type and populate the panel. Store mutable player progress in gameplay state. If a Prefab is rebuilt, resolve the current source through the instance before using a previously cached <strong class="ue">Actor</strong>.
