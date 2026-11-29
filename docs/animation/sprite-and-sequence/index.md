---
title: "Sequences, Timelines & Directional Playback"
chapter: 8
order: 2
section: "8.2"
permalink: /animation/sprite-and-sequence/
---

Author the frames in a Sequence asset, then assign the Sequence or a directional asset in the World2D component’s Source settings.

<figure class="guide-figure guide-figure--screenshot" id="sequence-editor-preview">
  <a href="{{ '/assets/images/animation/sequence-editor-preview.png' | relative_url }}" style="width: 100%;"><img src="{{ '/assets/images/animation/sequence-editor-preview.png' | relative_url }}" width="1920" height="1030" style="width: 100%; height: auto;" alt="World2D Sequence editor showing a four-frame character animation, its timeline and Texture Array source settings."></a>
</figure>

<h2 id="choose-a-frame-animation-asset">Choose a frame animation asset</h2>

Use a <strong class="w2d">Sequence</strong> for an ordered list of frames. Use a <strong class="w2d">Directional Animation</strong> when the displayed Sprite or Sequence should change with facing. In the Actor Blueprint, select <strong class="w2d">World2D Component</strong> → <strong class="ue">Details</strong> → <strong class="w2d">Source</strong> and choose <strong class="w2d">Direct</strong> for either playback source.

<span id="in-this-section"></span>

[Animation graphs and actions]({{ '/animation/sprite-and-sequence/animation-blueprints-variables-graphs-and-outputs/' | relative_url }})

<h2 id="import-atlas-frames-or-separate-images">Import atlas frames or separate images</h2>

In the Content Browser, create a <strong class="w2d">World2D Sequence</strong>. Open the asset and choose its source in Details.

| Source Type | Use it for | How to use it |
| --- | --- | --- |
| Grid Texture | Equal-sized cells in a single atlas | Assign the sheet and set Columns and Rows. A 512 × 256 sheet with four columns and two rows supplies eight 128 × 128 frames. |
| Texture Array | A set of separate texture assets | Add the source textures and set the playback list to their indices. Repeating an index reuses the same picture. |

Scrub the first, middle and last playback frames. Each crop should show one complete pose with a consistent baseline.

<div id="fig-8.2.1-01"></div>

<h2 id="set-frame-order-and-timing">Set frame order and timing</h2>

The atlas is a sheet of available pictures. The playback list is the order in which you want to use them. Select only the source frames for this action. Scrub each playback position and confirm that a neighboring action never appears.

Frame Rate sets the number of playback frames per second. Six playback frames at 12 fps take half a second at play rate 1. Loop is useful for a coin spin. Turn it off for an opening chest. If the loop jumps vertically, inspect frame alignment and pivot before changing playback speed.

<h2 id="key-regions-sockets-and-notifications">Key regions, sockets and notifications</h2>

Open the Sequence timeline and go to the frame where something changes. Add a selection or collision region key if the outline changes, a socket key if an attachment moves, or a notify if gameplay should respond at that moment.

For a footstep, put a notify on the contact frame and listen for On Sequence Notify. Scrub the hand socket separately to check a held item. Keep the selected playback order in mind if you later remove or reorder source frames.

<div id="fig-8.2.3-01"></div>

<h2 id="play-a-sequence-or-directional-animation">Play a sequence or directional animation</h2>

On the World2D component, use Direct mode and select Sequence as the source. Assign the sequence and choose whether it should start automatically and loop. From <strong class="ue">Blueprint</strong>, use Play Sequence, Pause Sequence or Set Sequence Frame when gameplay needs direct control.

For a character with several facings, assign each direction’s artwork in a directional animation. Test right, left, up and down against an obvious landmark. Use an angle offset for a consistently rotated set and hysteresis if a diagonal input flickers between two neighboring directions.
