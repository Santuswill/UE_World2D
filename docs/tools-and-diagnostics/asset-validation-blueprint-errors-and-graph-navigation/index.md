---
title: "Asset Validation, Blueprint Errors & Graph Navigation"
chapter: 12
order: 4
section: "12.4"
permalink: /tools-and-diagnostics/asset-validation-blueprint-errors-and-graph-navigation/
---

Open the <strong class="w2d">Prefab</strong> or animation asset, validate or compile it, and start with the first reported problem. Use its object or graph location when available. An invalid child can be absent from preview while valid neighbors still appear.

For a graph type change, follow the diagnostic to the affected node or pin, compare the new variable type with the connected input, and repair the connection. Compile again before addressing later messages. For a missing object reference, reassign the intended object in the owning Prefab and reopen the asset to check it was saved.

<p class="illustration" id="fig-12.4-01" lang="zh-CN"><code class="figure-id">FIG-12.4-01</code> （建议配图：展示一个可导航的编译错误，以及点击该错误后定位到的节点或引脚。）</p>
