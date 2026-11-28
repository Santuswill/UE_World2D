---
title: "Extension Setup, Supported Versions & Asset Import"
chapter: 8
order: 13
section: "8.3.1"
permalink: /animation/spine/extension-setup-supported-versions-and-asset-import/
---

Enable World2D and World2DSpine. Keep the exported skeleton JSON or binary .skel, its matching atlas and the texture pages together. Import the skeleton and provide the matching atlas when prompted. The skeleton asset also stores its atlas source. Use Reimport on that asset when the atlas changes. Open the resulting skeleton asset and check the page textures and the list of animations.

The adapter must match the Spine export series. The example distribution includes 3.8 and 4.3 runtimes, and those exports can coexist. For a different build, call Get Available Runtimes before choosing an export format. Renaming a .skel file or editing a version string does not convert its data.

<p class="illustration" id="fig-8.3.1-01" lang="zh-CN"><code class="figure-id">FIG-8.3.1-01</code> （建议配图：骨架资产的导入结果，标出导出版本、Atlas 页纹理和动画下拉列表。）</p>
