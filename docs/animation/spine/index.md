---
title: "Spine Import & Playback"
chapter: 8
order: 4
section: "8.4"
permalink: /animation/spine/
---

Enable World2DSpine to import a skeleton, preview its skin and clips, and assign it to a component or a Prefab object.

<h2 id="install-world2dspine">Install World2D Spine</h2>

World2D Spine 1.0.0 is a source plugin for Unreal Engine 5.8. It uses World2D and the Unreal C++ toolchain. [Install World2D (§1.1)]({{ '/getting-started/installation/' | relative_url }})

1. Close Unreal Editor. Download and extract [World2DSpine.zip (Google Drive)](https://drive.google.com/file/d/1Ed7XBnFhKilKJREcVvuHemeqWjOA_scf/view?usp=sharing).
2. Copy the extracted `World2DSpine` folder into the `Plugins` folder beside your `.uproject`. Check that the descriptor is at `YourProject/Plugins/World2DSpine/World2DSpine.uplugin`.
3. Before building, add a `spine-cpp` runtime for each Spine export series your project uses. For example, a skeleton exported with Spine 4.2.37 uses the 4.2 runtime.

<h2 id="add-a-spine-cpp-runtime">Add a spine-cpp runtime</h2>

Download the official source ZIP for your export series. Each link points to the Esoteric Software revision used by this plugin release. Paths in the third column start inside the extracted repository. Paths in the last column start inside `Plugins/World2DSpine/`.

| Spine export | Official source | Copy `include/` and `src/` from | Place them in |
| --- | --- | --- | --- |
| 3.8.x | [Download 3.8 ZIP](https://github.com/EsotericSoftware/spine-runtimes/archive/8b4844bd4b193ba9e54487ed397a777993cbad56.zip) | `spine-cpp/spine-cpp/` | `SpineCpp/3.8/` |
| 4.0.x | [Download 4.0 ZIP](https://github.com/EsotericSoftware/spine-runtimes/archive/425ce416bb218b28caeec47b317aa57cd7140375.zip) | `spine-cpp/spine-cpp/` | `SpineCpp/4.0/` |
| 4.1.x | [Download 4.1 ZIP](https://github.com/EsotericSoftware/spine-runtimes/archive/77a5db0ec6d16331f5efbaa7662bba9355bd3424.zip) | `spine-cpp/spine-cpp/` | `SpineCpp/4.1/` |
| 4.2.x | [Download 4.2 ZIP](https://github.com/EsotericSoftware/spine-runtimes/archive/e7dc1435fa4a0083ab431f1b28e083c14a1f5c68.zip) | `spine-cpp/spine-cpp/` | `SpineCpp/4.2/` |
| 4.3.x | [Download 4.3 ZIP](https://github.com/EsotericSoftware/spine-runtimes/archive/a1f7e8d9c40cc72fbefed8242456e6f2d1a71dca.zip) | `spine-cpp/` | `SpineCpp/4.3/` |

1. Copy both directories into the destination for that series. From the same source ZIP, copy `spine-cpp/LICENSE` alongside them. For 4.3, you should now have `SpineCpp/4.3/include/spine/`, `SpineCpp/4.3/src/spine/` and `SpineCpp/4.3/LICENSE`.
2. Open the project, enable **World2D Spine** under **Edit → Plugins**, and restart when prompted. Accept the prompt to rebuild the source modules, or close the editor and build the project’s **Development Editor** target from your IDE. Rebuild after adding another series.
3. Look for `World2DSpine: enabled 4.3` in the build log (substitute your series). In Blueprint, **Get Available Runtimes** lists the adapters compiled into this build. If your series is missing, check the version folder and rebuild.

<h2 id="choose-the-spine-asset-and-player">Choose the Spine asset and player</h2>

The <strong class="w2d">skeleton</strong> supplies bones, slots and named clips. Its <strong class="w2d">atlas</strong> maps attachments to texture pages. Inspect the imported skeleton asset for missing pages or clip names, then assign that asset to a Spine component on an Actor or to a Spine object inside a Prefab.

<span id="in-this-section"></span>

[Locomotion, tracks and aim]({{ '/animation/spine/locomotion-with-blend-1d-forward-and-backward-movement/' | relative_url }}) · [Equipment and rendering]({{ '/animation/spine/bones-slots-sockets-and-attaching-components/' | relative_url }})

<h2 id="import-a-matching-skeleton-and-atlas">Import a matching skeleton and atlas</h2>

Keep the exported skeleton JSON or binary `.skel`, its matching atlas and the texture pages together. Import the skeleton and provide the matching atlas when prompted. The skeleton asset also stores its atlas source. Use Reimport on that asset when the atlas changes. Open the resulting skeleton asset and check the page textures and the list of animations.

Exports from different series can coexist when their adapters are available. The plugin selects the adapter from the version stored in each skeleton.

<div id="fig-8.3.1-01"></div>

<h2 id="preview-a-skin-and-initial-clip">Preview a skin and initial clip</h2>

Open the imported skeleton, choose a skin with visible attachments and preview one looping clip. Then create a Spine object in a <strong class="w2d">Prefab</strong> or add a World2DSpine component to an <strong class="ue">Actor</strong>. Choose Direct, assign the Skeleton Asset and select that same clip as Initial Animation.

<figure class="guide-figure guide-figure--screenshot">
  <a href="{{ '/assets/images/animation/spine-skin-clip-preview.png' | relative_url }}" style="width: 100%;"><img src="{{ '/assets/images/animation/spine-skin-clip-preview.png' | relative_url }}" width="1920" height="1039" style="width: 100%; height: auto;" alt="Spineboy in the skeleton preview with the Skins menu above the viewport and the walk clip selected in the Animation timeline below."></a>
</figure>

Compare the skeleton preview, the Prefab preview and Play. If only the game is blank, check the instance, camera plane and layer. If all three are blank, inspect atlas textures and skin selection first. Choose a default skin when the setup pose has no visible attachment.

<h2 id="choose-direct-playback-or-a-graph">Choose direct playback or a graph</h2>

In Direct mode, choose Skeleton Asset, Initial Animation and Loop in the component’s Spine category. This is enough for an idle creature or background prop. Use Play Animation or Queue Animation for simple scripted sequences.

In <strong class="w2d">Animation Blueprint</strong> mode, assign <strong class="w2d">Animation Class</strong>. Bound Skeleton shows the skeleton supplied by that class. The class alone should work in <strong class="w2d">Prefab</strong> preview and at runtime. When you compile or save after switching modes, the inactive mode’s asset reference is cleared.
