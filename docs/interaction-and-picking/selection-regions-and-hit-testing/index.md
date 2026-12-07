---
title: "Image Picking, Clicks & Highlights"
chapter: 7
order: 2
section: "7.2"
permalink: /interaction-and-picking/selection-regions-and-hit-testing/
---

Edit the hit target on the artwork or its parent Image, then bind the interaction on the running Prefab instance.

<h2 id="inspect-the-pickable-outline">Inspect the pickable outline</h2>

In a Sprite or Sequence, inspect the selection region used for pointer hit testing. A rectangle works well for a large button-like target. A closer outline helps when adjacent pictures overlap or transparent corners should let clicks through.

Enable <strong class="w2d">Selection Region</strong> in the <strong class="w2d">Prefab</strong> and move the pointer just inside and outside the outline. Compare it with <strong class="w2d">Draw Bounds</strong>. A transparent area inside the draw rectangle may still be pickable if your chosen selection shape covers it.

<h2 id="pick-a-component-and-outline-a-character">Pick a component and outline a character</h2>

On a World2D Component, choose **Selection Mode** to define what a pointer can hit. **None** skips the visual. **Use Asset** follows the authored selection region (or an interactive Image Region). **Bounds** includes transparent corners of the drawn rectangle. **Alpha** lets clicks through pixels whose opacity is at or below **Alpha Threshold** (default `0.5`). For materials and widgets sampled from the GPU, picking uses the latest completed readback. The first sample can take a frame or more to arrive.

In Blueprint, get the **World2D Viewport Subsystem** and call **Get Selection Under Cursor**. It returns the topmost selectable World2D Component under the pointer. Check that the result is valid before calling **Get Owner**.

Choose **Outline Mode** independently. For a single visual, choose **Individual** and call **Set Highlighted** on the component. For a character made of several visuals, choose **Merged** on the body and equipment and call **Set Actor Outline** with their owning Actor and the desired style. Leave the nameplate and shadow at **None** to exclude them. New visuals default to **None** for both selection and outline.

<h2 id="paint-a-clickable-image-region">Paint a clickable image region</h2>

Select the parent Image in the <strong class="w2d">Prefab</strong>. Add an <strong class="w2d">Image Region</strong> under it and paint the part of the picture that should respond, such as the drawer handle. Give the region a recognizable interaction name. Paint enough area to click comfortably at the smallest expected view size.

Keep one region per independently clickable item. For a stack of tapes where each tape has its own description, paint separate regions and test the gaps. The region is tied to the image, so moving the parent keeps the hit area aligned.

<figure class="guide-figure guide-figure--screenshot" id="fig-10.3-01">
  <a href="{{ '/assets/images/interaction-and-picking/dispatch-call-sheet-region.png' | relative_url }}" style="width: 100%;"><img src="{{ '/assets/images/interaction-and-picking/dispatch-call-sheet-region.png' | relative_url }}" width="1920" height="1030" style="width: 100%; height: auto;" alt="In the PF_Story_Studio Prefab, the Dispatch call sheet ImageRegion is selected under Studio, and its painted mask covers the sheet on the desk."></a>
</figure>

<h2 id="handle-hover-and-click-events">Handle hover and click events</h2>

On the <strong class="w2d">Prefab</strong> instance, bind On <strong class="w2d">Image Region</strong> Mouse Enter, On Image Region Mouse Leave and On Image Region Clicked as needed. A click requires pressing and releasing the same button on the same active region. Pressing inside and releasing outside should cancel it.

Enable Highlight On Hover on the intended region and give the highlight a visible style. Enter and leave across an uncovered edge first. If events arrive but the artwork looks unchanged, check the runtime highlight permission and style rather than enlarging the hit area.

<h2 id="trace-a-missed-click-or-highlight">Trace a missed click or highlight</h2>

If clicks fail, temporarily log enter, leave and click separately. No enter usually points to geometry, disabled interaction, draw order or a hit-testable UI element above the scene. Enter followed by leave before release can explain a missing click.

Inspect the topmost widget under the pointer. A decorative HUD panel can let pointer events through while its actual buttons still receive clicks. If a correctly clicked region has no highlight, inspect Highlight On Hover, the highlight style and any per-instance override.

<div id="fig-10.10-01"></div>
