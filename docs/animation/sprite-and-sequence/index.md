---
title: "Sequence & Directional Animation"
chapter: 8
order: 2
section: "8.2"
permalink: /animation/sprite-and-sequence/
---

A Sequence plays images in order. A Directional Animation picks a Sprite or Sequence from the facing angle. To build a four-way walk, edit each walk cycle in a Sequence, then assign the cycles to the sectors of one Directional Animation.

<figure class="guide-figure guide-figure--screenshot" id="sequence-editor-preview">
  <a href="{{ '/assets/images/animation/sequence-editor-preview.png' | relative_url }}" style="width: 100%;"><img src="{{ '/assets/images/animation/sequence-editor-preview.png' | relative_url }}" width="1920" height="1030" style="width: 100%; height: auto;" alt="World2D Sequence editor showing a four-frame character animation, its timeline and Texture Array source settings."></a>
</figure>

<figure class="guide-figure guide-figure--screenshot" id="directional-animation-editor">
  <a href="{{ '/assets/images/animation/directional-animation-editor.png' | relative_url }}" style="width: 100%;"><img src="{{ '/assets/images/animation/directional-animation-editor.png' | relative_url }}" width="1920" height="1030" style="width: 100%; height: auto;" alt="World2D Directional Animation editor showing the 225-degree sector selected on an eight-direction wheel and a preview of the down-left character animation."></a>
</figure>

<span id="in-this-section"></span>

<h2 id="choose-a-frame-animation-asset">Choose the asset to edit</h2>

| Task | Asset | Example in World2DDemo |
| --- | --- | --- |
| Change the frames, timing or hand socket for one action | **World2D Sequence** | `/Game/Levels/Roguelike/Sequences/Sequence_Hero_Idle_DownRight` |
| Change the artwork shown when a character turns | **World2D Directional Animation** | `/Game/Levels/Roguelike/Animations/DirectAnim_TopDown_Hero_Idle` |

<h2 id="import-atlas-frames-or-separate-images">Sequence · choose the frame sources</h2>

Create a **World2D Sequence** in the Content Browser and double-click it. In **Details → Source**, choose the **Source Type** that matches your artwork.

| Source Type | How to set it up |
| --- | --- |
| **Grid Texture** | Assign the atlas to **Grid Texture**. Open **Edit Frame Sources**, set **Columns** and **Rows**, select the cells for this action, then click **Apply**. Applying the selection fills an empty timeline. |
| **Texture Array** | Add the individual images to **Textures**. Under **Frames**, enter the texture indices in playback order, starting at `0`. For example, `0, 1, 2, 1` makes a four-frame cycle from three images. |

<div id="fig-8.2.1-01"></div>

<h2 id="set-frame-order-and-timing">Sequence · edit the timeline and preview playback</h2>

1. Select a frame in the timeline. Its **Source Index** chooses the image at that playback position. Right-click the frame row to insert or delete a frame. Repeat a source index in adjacent frames to hold a pose longer.
2. Set **Frame Rate** in frames per second. The four-frame example takes half a second at 8 fps and play rate 1. Enable **Playback → Loop** for a repeating idle or clear it for a one-shot action.
3. Press **Play**, then pause and step through the frames. If the character’s feet shift, set the shared anchor in **PivotEdit** and use **OffsetEdit** to correct individual poses. The transport’s loop button controls the editor preview.

<h2 id="key-regions-sockets-and-notifications">Sequence · edit frame-specific behavior</h2>

| Task | How to edit it |
| --- | --- |
| Change a selection or collision outline | Right-click the **Selection** or **Collision** track at the desired frame and choose **Add Key**. Edit the shape in the corresponding region mode. The key holds until the next key. Use **Add Empty Key** where the region should stop. |
| Move an attachment with the artwork | In **SocketEdit**, select the socket track and key its transform on the frame where the hand moves. Step through neighboring frames to check the attachment. |
| Trigger a gameplay event | Right-click the **Notify** track on the contact frame and add a notify, for example a footstep. Handle **On Sequence Notify** on the playing component. |

<div id="fig-8.2.3-01"></div>

<h2 id="edit-a-directional-animation">Directional Animation · assign and preview facings</h2>

1. Create a **World2D Directional Animation** in the Content Browser and open it. Set **Directions** to the number of facings you have. Four sectors start at 0° (right), 90° (up), 180° (left) and 270° (down). Changing the count rebuilds the wheel and keeps assignments at matching angles.
2. Left-click a sector. In **Direction Details → Animation**, assign a **World2D Sprite** for a still pose or a **World2D Sequence** for an animated one. Use **Center Angle** to move that sector. To reuse right-facing art for the left sector, assign the same asset and set **Mirror** to `X = -1, Y = 1`.
3. Right-drag on the wheel or enter a **Preview Angle**. Watch **Animation Preview** as you cross from one sector to the next. If every facing is rotated by the same amount, adjust **Angle Offset**. If the artwork flickers near a sector boundary, increase **Hysteresis**.
4. To change the displayed Sequence’s frames or source notifies, click **Edit Source**. For an event shared by all facings, add it to a directional track under **Notify Tracks**. **Use Source Notifies** controls whether the selected sector also delivers its Sequence’s own events.

<h2 id="play-a-sequence-or-directional-animation">Play the asset on a World2D Component</h2>

In an Actor Blueprint, select the **World2D Component** and open **Details → Source**. Set **Animation Mode** to **Direct**, then choose the matching **Source Type**.

| Source Type | Setup and runtime use |
| --- | --- |
| **Sequence** | Assign **Sequence**. Enable **Auto Play Sequence** to start on initialization, then set **Loop Sequence** and **Sequence Play Rate** for this instance. In Blueprint, use **Play Sequence**, **Pause Sequence** or **Set Sequence Frame** to control playback. |
| **Directional Animation** | Assign **Directional Animation**. For movement-driven facing, enable **Auto Update Movement** and **Use Movement Direction**. Below **Direction Speed Threshold**, the character keeps its last facing. For aim-driven facing, turn off **Use Movement Direction** and write the aim angle in degrees to **Direct Animation Direction**. Use **Play Directional Animation** to start an asset with a direction, loop flag and play rate. |

In Play mode, turn the character through each facing and stop. Check its artwork and final facing in the World2D Camera. To switch between idle and movement based on speed, see [8.3 · Animation Graphs, States & Actions]({{ '/animation/sprite-and-sequence/animation-blueprints-variables-graphs-and-outputs/' | relative_url }}).
