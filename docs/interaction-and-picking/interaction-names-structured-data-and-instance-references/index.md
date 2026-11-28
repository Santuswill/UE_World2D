---
title: "Interaction Data & Inspection Panels"
chapter: 7
order: 4
section: "7.4"
permalink: /interaction-and-picking/interaction-names-structured-data-and-instance-references/
---

Store descriptions on each interactive object and let one panel read the source from the event.

<h2 id="identify-the-source-and-read-its-data">Identify the source and read its data</h2>

Interaction Name tells the receiver what kind of interaction occurred. Data carries typed fields, such as a display title, image and description. The object reference identifies the exact source inside its current <strong class="w2d">Prefab</strong> instance.

Use one struct for all objects that a single panel can display. On the event, read the data, check its struct type and populate the panel. Store mutable player progress in gameplay state. If a Prefab is rebuilt, resolve the current source through the instance before using a previously cached <strong class="ue">Actor</strong>.

<h2 id="populate-an-evidence-panel">Populate an evidence panel</h2>

Put each evidence item’s English title, Chinese title, descriptions and image in its <strong class="w2d">Image Region</strong> Data. Bind one click handler on the scene instance. When the player clicks, read the event’s data and show the saved image and the text for the selected language.

Keep the inspected item in the panel while it is open. On a language change, reread the other text fields from that item. Test with two ordinary tapes and the hidden tape so the handler proves it can display different findings without a branch for each object.

<p class="illustration" id="fig-10.9-01" lang="zh-CN"><code class="figure-id">FIG-10.9-01</code> （建议配图：在证物 Image Region 的 Data 中展开双语字段，同图显示读取该物件的面板。）</p>
