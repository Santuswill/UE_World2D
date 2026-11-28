---
title: "Asset Validation & Batch Editing"
chapter: 12
order: 3
section: "12.3"
permalink: /tools-and-diagnostics/asset-validation-blueprint-errors-and-graph-navigation/
---

Use the editor’s diagnostics for broken references or graph pins. Use Content Browser tools when several assets need the same edit.

<h2 id="locate-a-validation-or-compile-error">Locate a validation or compile error</h2>

Open the <strong class="w2d">Prefab</strong> or animation asset, validate or compile it, and start with the first reported problem. Use its object or graph location when available. An invalid child can be absent from preview while valid neighbors still appear.

For a graph type change, follow the diagnostic to the affected node or pin, compare the new variable type with the connected input, and repair the connection. Compile again before addressing later messages. For a missing object reference, reassign the intended object in the owning Prefab and reopen the asset to check it was saved.

<p class="illustration" id="fig-12.4-01" lang="zh-CN"><code class="figure-id">FIG-12.4-01</code> （建议配图：展示一个可导航的编译错误，以及点击该错误后定位到的节点或引脚。）</p>

<h2 id="rename-or-edit-assets-in-bulk">Rename or edit assets in bulk</h2>

In the <strong class="ue">Content Browser</strong>, select the assets that should change together, right-click and choose <strong class="w2d">Batch Rename...</strong>. Choose replacement, prefix or suffix. Review the old and new names in the preview before confirming. Try a small group such as three related environment textures first.

Check for an empty result or a name already used in the destination folder. For ordinary bulk property changes, Unreal’s native <strong class="ue">Property Matrix</strong> is available for supported properties. Inspect one asset afterward to confirm the common value changed as intended.

<p class="illustration" id="fig-12.5-01" lang="zh-CN"><code class="figure-id">FIG-12.5-01</code> （建议配图：批量重命名窗口显示所选模式、原名和新名预览。）</p>
