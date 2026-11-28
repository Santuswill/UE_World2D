---
title: "Building a Click-to-Inspect Evidence Panel"
chapter: 10
order: 9
section: "10.9"
permalink: /interaction-and-picking/building-a-click-to-inspect-evidence-panel/
---

Put each evidence item’s English title, Chinese title, descriptions and image in its <strong class="w2d">Image Region</strong> Data. Bind one click handler on the scene instance. When the player clicks, read the event’s data and show the saved image and the text for the selected language.

Keep the inspected item in the panel while it is open. On a language change, reread the other text fields from that item. Test with two ordinary tapes and the hidden tape so the handler proves it can display different findings without a branch for each object.

<p class="illustration" id="fig-10.9-01" lang="zh-CN"><code class="figure-id">FIG-10.9-01</code> （建议配图：在证物 Image Region 的 Data 中展开双语字段，同图显示读取该物件的面板。）</p>
