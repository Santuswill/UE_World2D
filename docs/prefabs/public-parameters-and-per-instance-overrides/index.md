---
title: "Public Parameters & Per-Instance Overrides"
chapter: 2
order: 8
section: "2.8"
permalink: /prefabs/public-parameters-and-per-instance-overrides/
---

Expose a property that callers should be allowed to change, such as a gate’s Enabled flag. Give the public parameter a descriptive name and compile the <strong class="w2d">Prefab</strong> graph so the placement can see it. Keep unrelated internal fields private to the layout.

Place two copies and override the parameter on one. Clear that override to inherit the asset value again. For a value required before objects initialize, pass it with Spawn Prefab With Parameters. Use Set Prefab Parameter on the instance for a later gameplay change.

<p class="illustration" id="fig-3.8-01" lang="zh-CN"><code class="figure-id">FIG-3.8-01</code> （建议配图：并排显示模板中公开的参数和一个放置实例对该参数的覆盖。）</p>
