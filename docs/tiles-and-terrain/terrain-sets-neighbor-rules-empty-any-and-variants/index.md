---
title: "Terrain Sets: Neighbor Rules, Empty, Any & Variants"
chapter: 6
order: 9
section: "6.9"
permalink: /tiles-and-terrain/terrain-sets-neighbor-rules-empty-any-and-variants/
---

A Terrain Set chooses a display tile by looking at nearby terrain. Assign each candidate its neighbor pattern, then paint a patch with an interior, an outside edge and a corner. Check those three locations before adding more variants.

Use Empty where the neighbor must be vacant. Use Any where a neighbor may be any terrain but must be present. For a named terrain, require that specific terrain. If an edge chooses the wrong picture, inspect the matched neighborhood and the set’s corner/side or dual-grid rules.

<p class="illustration" id="fig-4.9-01" lang="zh-CN"><code class="figure-id">FIG-4.9-01</code> （建议配图：显示一条边缘规则及其匹配邻格，标出 Empty、Any 和指定 Terrain 的区别。）</p>
