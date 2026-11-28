---
title: "Parameter Overrides & Nested Prefabs"
chapter: 2
order: 4
section: "2.4"
permalink: /prefabs/public-parameters-and-per-instance-overrides/
---

A public parameter lets the author of a Prefab choose which settings other placements can change. For example, expose a gate’s <strong class="w2d">Enabled</strong> flag once and let each room decide whether its gate starts active.

## Expose a field on the source Prefab

1. Open the Prefab in <strong class="ue">Designer</strong>. Right-click the gate in the <strong class="w2d">World2D Outliner</strong>, choose <strong class="w2d">Expose Property</strong>, and pick its <strong class="w2d">Enabled</strong> field.
2. Choose <strong class="w2d">Create public parameter</strong>. In <strong class="ue">Graph</strong> → <strong class="ue">My Blueprint</strong>, rename the variable (for example, `GateEnabled`), set its default, then <strong class="ue">Compile</strong> and save. To drive several compatible fields with one value, use <strong class="w2d">Bind to</strong> and select an existing parameter of the same type.
3. Select a placement of this Prefab. In <strong class="ue">Details</strong> → <strong class="w2d">Parameters</strong> → <strong class="w2d">Parameter Overrides</strong>, check the box beside `GateEnabled`, then set its Boolean value. The override checkbox and the Boolean value are separate controls. Clear the override checkbox to inherit the asset default again.

## Set a parameter in Blueprint

| When the value is needed | Nodes to use |
| --- | --- |
| Before child Actors run their Construction Scripts | Call <strong class="w2d">Set Prefab Parameter Override</strong> with the asset, a parameters variable, the public name and a matching value. On success, pass that variable to <strong class="w2d">Spawn Prefab With Parameters</strong>. |
| After the room exists | Drag from the instance reference and call <strong class="w2d">Set Prefab Parameter</strong> with the public name and a value of the declared type. |

For a quick check, leave the default enabled and override one placement to false. In Play, the gate should be active only in the placement that inherited the default.

<p class="illustration" id="fig-3.8-01" lang="zh-CN"><code class="figure-id">FIG-3.8-01</code> （建议配图：并排显示模板中公开的参数和一个放置实例对该参数的覆盖。）</p>

## Place a child layout

1. Open the parent asset in the <strong class="w2d">Prefab Editor</strong>. In the <strong class="w2d">World2D Outliner</strong>, use <strong class="w2d">New Object</strong> → <strong class="w2d">Prefab</strong>.
2. Select the new row. In <strong class="ue">Details</strong> → <strong class="w2d">Prefab</strong> → <strong class="w2d">Prefab Asset</strong>, choose the child asset. Parent and child must use the same <strong class="w2d">Plane</strong>. The child’s references must not lead back to the parent.
3. Set the placement’s <strong class="w2d">Transform</strong> to position the child as a unit. To move a wall within every copy, open the child asset and move the wall there.

## Change only one copy

Select the nested row in the parent Prefab. In <strong class="ue">Details</strong> → <strong class="w2d">Parameters</strong> → <strong class="w2d">Parameter Overrides</strong>, enable the override for the child’s public parameter and set its value. For example, two placements of a doorway can share the same layout while only one starts with its gate open.
