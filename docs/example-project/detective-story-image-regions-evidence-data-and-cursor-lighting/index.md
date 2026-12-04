---
title: "Detective Story"
chapter: 13
order: 3
section: "13.3"
permalink: /example-project/detective-story-image-regions-evidence-data-and-cursor-lighting/
---

Use the story scene to see how a painted image region supplies evidence to a bilingual case file.

<figure class="guide-figure guide-figure--screenshot" id="fig-13.4-01">
  <a href="{{ '/assets/images/example-project/the-last-broadcast.png' | relative_url }}" style="width: 100%;"><img src="{{ '/assets/images/example-project/the-last-broadcast.png' | relative_url }}" width="1920" height="1080" style="width: 100%; height: auto;" alt="A microphone is lit by the cursor inside Studio A in The Last Broadcast."></a>
</figure>

<h2 id="inspect-evidence-and-cursor-lighting">Inspect evidence and cursor lighting</h2>

First, [install World2D in the example project]({{ '/example-project/' | relative_url }}#set-up-the-example-project). Open `World2DDemo.uproject` from the [separate example project](https://drive.google.com/file/d/1gmHnyA4FoHrw0Kp7Idx5vbLlEB-LaM0h/view?usp=sharing). In its Content Browser, `/Game/` refers to the project’s **Content** folder. Open the map at `/Game/Levels/Story/L_Story_LastBroadcast`.

| To inspect | Open | Check in Play |
| --- | --- | --- |
| Clickable evidence | `PF_Story_Studio`, `PF_Story_Control` | Select an ImageRegion and inspect its titles, descriptions and picture in <strong class="w2d">Data</strong>. Click two different items. |
| Cursor light | `BP_Story_Controller`, `BP_Story_View` | Move the cursor through the scene and compare its position with the pool of light. |
| Bilingual inspection and accusation | `WBP_Story_CaseFile` | Switch language with the case file open. Inspect the suspect cards, confirmation prompt and result. |
