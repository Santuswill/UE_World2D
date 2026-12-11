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

If a placed object is missing from the preview, select its Outliner row and read the diagnostic in the upper-left corner of the Designer viewport. Red text identifies errors such as a missing **Actor Class**. Orange text identifies warnings, including those from nested Prefabs. When several objects are selected, the messages identify the object by name. Fix the indicated property and rebuild the preview to check that the message clears.

For a graph type change, follow the diagnostic to the affected node or pin, compare the new variable type with the connected input, and repair the connection. Compile again before addressing later messages. For a missing object reference, reassign the intended object in the owning Prefab and reopen the asset to check it was saved.

<div id="fig-12.4-01"></div>

<h2 id="rename-or-edit-assets-in-bulk">Rename or edit assets in bulk</h2>

In the <strong class="ue">Content Browser</strong>, select the assets that should change together, right-click and choose <strong class="w2d">Batch Rename...</strong>. Choose replacement, prefix or suffix. Review the old and new names in the preview before confirming. Try a small group such as three related environment textures first.

Check for an empty result or a name already used in the destination folder. For ordinary bulk property changes, Unreal’s native <strong class="ue">Property Matrix</strong> is available for supported properties. Inspect one asset afterward to confirm the common value changed as intended.

<div id="fig-12.5-01"></div>
