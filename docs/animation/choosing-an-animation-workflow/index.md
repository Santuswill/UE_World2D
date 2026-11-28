---
title: "Animation Workflow Selection"
chapter: 8
order: 1
section: "8.1"
permalink: /animation/choosing-an-animation-workflow/
---

Choose the asset from the art you have and the playback method from the signals that change the pose.

<h2 id="choose-art-and-playback">Choose art and playback</h2>

| What the artwork or gameplay needs | Where to start |
| --- | --- |
| A looping coin, sign or other frame animation | Create a World2D Sequence and play it directly on a World2D component. |
| Different Sprite or Sequence samples for different facings | Configure a Directional Animation asset, then select it as the component’s Direct source. |
| States, transitions or interruptible actions | Create a World2D Animation Blueprint, connect a pose to Output and assign its class to the component. |
| Imported bones, skins and layered clips | Enable World2DSpine, import the skeleton with its atlas and textures, then assign it to a Spine component or Prefab object. |

[Author frame animation]({{ '/animation/sprite-and-sequence/' | relative_url }}#import-atlas-frames-or-separate-images) · [Build an animation graph]({{ '/animation/sprite-and-sequence/animation-blueprints-variables-graphs-and-outputs/' | relative_url }}#connect-a-pose-to-output) · [Set up Spine]({{ '/animation/spine/' | relative_url }}#import-a-matching-skeleton-and-atlas)
