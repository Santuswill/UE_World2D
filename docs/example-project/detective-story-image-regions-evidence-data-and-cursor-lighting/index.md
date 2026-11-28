---
title: "Detective Story"
chapter: 13
order: 4
section: "13.4"
permalink: /example-project/detective-story-image-regions-evidence-data-and-cursor-lighting/
---

Use the story scene to see how a painted image region supplies evidence to a bilingual case file.

<h2 id="inspect-evidence-and-cursor-lighting">Inspect evidence and cursor lighting</h2>

Open `Content/Levels/Story/L_Story_LastBroadcast`.

| To inspect | Open | Check in Play |
| --- | --- | --- |
| Clickable evidence | `PF_Story_Studio`, `PF_Story_Control` | Select an ImageRegion and inspect its titles, descriptions and picture in <strong class="w2d">Data</strong>. Click two different items. |
| Cursor light | `BP_Story_Controller`, `BP_Story_View` | Move the cursor through the scene and compare its position with the pool of light. |
| Bilingual inspection and accusation | `WBP_Story_CaseFile` | Switch language with the case file open. Inspect the suspect cards, confirmation prompt and result. |

<p class="illustration" id="fig-13.4-01" lang="zh-CN"><code class="figure-id">FIG-13.4-01</code> （建议配图：截取一个普通证物的查看面板，保留场景和 Case File 入口，不展示案件答案。）</p>
