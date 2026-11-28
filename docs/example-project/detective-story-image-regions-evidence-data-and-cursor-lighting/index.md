---
title: "Detective Story: Image Regions, Evidence Data & Cursor Lighting"
chapter: 13
order: 4
section: "13.4"
permalink: /example-project/detective-story-image-regions-evidence-data-and-cursor-lighting/
---

Open <code class="name">L_Story_LastBroadcast</code> in Content/Levels/Story. Inspect the parent images and their clickable children in <code class="name">PF_Story_Studio</code> and <code class="name">PF_Story_Control</code>. Choose an evidence region and read its Data to find the titles, descriptions and picture used by the inspection panel.

In Play, move the cursor to light the room, inspect two items, then switch language with the case file open. Open <code class="name">WBP_Story_CaseFile</code> for the suspect cards, accusation confirmation and result. The room change and the accusation both start from interactions, but only the accusation needs a confirmation dialog.

<p class="illustration" id="fig-13.4-01" lang="zh-CN"><code class="figure-id">FIG-13.4-01</code> （建议配图：截取一个普通证物的查看面板，保留场景和 Case File 入口，不展示案件答案。）</p>
