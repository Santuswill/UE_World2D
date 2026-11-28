---
title: "Spine Import & Playback"
chapter: 8
order: 4
section: "8.4"
permalink: /animation/spine/
---

Enable World2DSpine to import a skeleton, preview its skin and clips, and assign it to a component or a Prefab object.

<h2 id="choose-the-spine-asset-and-player">Choose the Spine asset and player</h2>

The <strong class="w2d">skeleton</strong> supplies bones, slots and named clips. Its <strong class="w2d">atlas</strong> maps attachments to texture pages. Inspect the imported skeleton asset for missing pages or clip names, then assign that asset to a Spine component on an Actor or to a Spine object inside a Prefab.

<span id="in-this-section"></span>

[Locomotion, tracks and aim]({{ '/animation/spine/locomotion-with-blend-1d-forward-and-backward-movement/' | relative_url }}) · [Equipment and rendering]({{ '/animation/spine/bones-slots-sockets-and-attaching-components/' | relative_url }})

<h2 id="import-a-matching-skeleton-and-atlas">Import a matching skeleton and atlas</h2>

Enable World2D and World2DSpine. Keep the exported skeleton JSON or binary .skel, its matching atlas and the texture pages together. Import the skeleton and provide the matching atlas when prompted. The skeleton asset also stores its atlas source. Use Reimport on that asset when the atlas changes. Open the resulting skeleton asset and check the page textures and the list of animations.

The adapter must match the Spine export series. Call <strong class="w2d">Get Available Runtimes</strong> in the installed build to see which adapters it provides. Exports from different series can coexist when their adapters are available.

<p class="illustration" id="fig-8.3.1-01" lang="zh-CN"><code class="figure-id">FIG-8.3.1-01</code> （建议配图：骨架资产的导入结果，标出导出版本、Atlas 页纹理和动画下拉列表。）</p>

<h2 id="preview-a-skin-and-initial-clip">Preview a skin and initial clip</h2>

Open the imported skeleton, choose a skin with visible attachments and preview one looping clip. Then create a Spine object in a <strong class="w2d">Prefab</strong> or add a World2DSpine component to an <strong class="ue">Actor</strong>. Choose Direct, assign the Skeleton Asset and select that same clip as Initial Animation.

Compare the skeleton preview, the Prefab preview and Play. If only the game is blank, check the instance, camera plane and layer. If all three are blank, inspect atlas textures and skin selection first. Choose a default skin when the setup pose has no visible attachment.

<h2 id="choose-direct-playback-or-a-graph">Choose direct playback or a graph</h2>

In Direct mode, choose Skeleton Asset, Initial Animation and Loop in the component’s Spine category. This is enough for an idle creature or background prop. Use Play Animation or Queue Animation for simple scripted sequences.

In <strong class="w2d">Animation Blueprint</strong> mode, assign <strong class="w2d">Animation Class</strong>. Bound Skeleton shows the skeleton supplied by that class. The class alone should work in <strong class="w2d">Prefab</strong> preview and at runtime. When you compile or save after switching modes, the inactive mode’s asset reference is cleared.
