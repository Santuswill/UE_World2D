---
title: "Blueprint Nodes & Events"
chapter: 14
order: 1
section: "14.1"
permalink: /reference/blueprint-node-index/
---

Look up a callable operation when gameplay initiates work, or an event when a World2D system reports a change.

<h2 id="find-a-blueprint-node">Find a Blueprint node</h2>

In a <strong class="ue">Blueprint</strong>, drag from a typed component or instance reference to narrow the node search. This index links common Blueprint operations to worked examples.

| Find a node | Use it on | Guide |
| --- | --- | --- |
| Set UI Material · Get or Create Dynamic UI Material | World2D Component in Direct Image mode | [3.1 · Change one Image at runtime]({{ '/rendering-and-visuals/the-world2d-component-and-its-visual-sources/' | relative_url }}#draw-an-image-with-a-ui-material) |
| Get Grid Cell At World Position · Get Grid Cell Center World | World2D Grid Component | [6.1 · Locate a grid cell]({{ '/tiles-and-terrain/tile-placement-grid-anchor-and-placement-offset/' | relative_url }}#draw-a-runtime-grid) |
| Collect Overlay Chunks · Submit Overlay Chunk | World2D Grid Overlay Library | [6.1 · Color visible cells]({{ '/tiles-and-terrain/tile-placement-grid-anchor-and-placement-offset/' | relative_url }}#color-grid-overlay-chunks) |
| Find Palette Tile · Set Auto Streaming | Tile library / TileLayer component | [6.3 · Generate and stream an Auto layer]({{ '/tiles-and-terrain/tile-palettes-brushes-and-per-brush-overrides/' | relative_url }}#generate-and-stream-auto-tiles) |
| Create Prefab Asset Query · Sample Mask · Get Point Ids | Loaded Prefab asset / asset query | [7.3 · Read authored masks and points]({{ '/interaction-and-picking/shaped-areas-geometry-anchors-bounds-and-infinite-rectangles/' | relative_url }}#paint-and-query-numeric-masks) |
| Get Selection Under Cursor · Set Actor Outline | World2D Viewport Subsystem / World2D Component | [7.2 · Select and outline a character]({{ '/interaction-and-picking/selection-regions-and-hit-testing/' | relative_url }}#pick-a-component-and-outline-a-character) |
| Spawn World 2D <strong class="w2d">Prefab</strong> · Spawn Prefab With Parameters | World context and a Prefab asset | <a href="{{ '/prefabs/prefab-assets-placements-and-runtime-instances/' | relative_url }}#spawn-and-keep-the-instance">2.1 · Prefab Assets &amp; Instances</a> · <a href="{{ '/prefabs/public-parameters-and-per-instance-overrides/' | relative_url }}">2.4 · Parameter Overrides &amp; Nested Prefabs</a> |
| Get Object Data · Get Object Metadata | A runtime object reference | <a href="{{ '/prefabs/object-references-ids-and-metadata/' | relative_url }}">2.5 · Object References, Data &amp; Events</a> |
| Capture Prefab Instance State · Restore Prefab Instance State | Prefab instance | <a href="{{ '/prefabs/saving-instance-state-and-building-checkpoints/' | relative_url }}">2.7 · Instance State &amp; Checkpoints</a> |
| Add Movement Input 2D · Jump · Stop Jumping | <strong class="w2d">World2D Movement</strong> | <a href="{{ '/collision-and-movement/setting-up-a-moving-body/' | relative_url }}#build-a-moving-body">5.1 · Build a moving body</a> · <a href="{{ '/collision-and-movement/gravity-jump-speed-hold-time-and-estimated-height/' | relative_url }}#set-jump-height-and-hold-time">5.4 · Set jump height and hold time</a> |
| Drop Through Platform | World2D Movement | <a href="{{ '/collision-and-movement/gravity-jump-speed-hold-time-and-estimated-height/' | relative_url }}#drop-through-a-platform">5.4 · Drop through a platform</a> |
| World2D AI Move To · World2D Move Along Route · World2D Move In Area | Agent and destination | <a href="{{ '/navigation-and-route-following/authoring-points-routes-and-patrol-paths/' | relative_url }}#move-to-a-location-or-actor">10.2 · Move to a location or Actor</a> · <a href="{{ '/navigation-and-route-following/authoring-points-routes-and-patrol-paths/' | relative_url }}#choose-route-traversal">10.2 · Choose route traversal</a> · <a href="{{ '/navigation-and-route-following/roaming-inside-a-shaped-or-painted-area/' | relative_url }}#roam-inside-an-area">10.3 · Roam inside an area</a> |
| Emit Noise · Get <strong class="ue">Actor</strong> Perception | Stimulus / listener | <a href="{{ '/ai-perception/sight-range-field-of-view-facing-and-occlusion/' | relative_url }}#emit-and-locate-noise">11.2 · Emit and locate noise</a> · <a href="{{ '/ai-perception/blueprint-events-per-sense-changes-and-overall-target-state/' | relative_url }}#remember-a-lost-target">11.3 · Remember a lost target</a> |
| Flash Color · Stop Flash Color | Visual component | <a href="{{ '/rendering-and-visuals/tint-opacity-and-flash-color/' | relative_url }}#color-and-opacity">3.6 · Tint, Opacity &amp; Flash</a> |
| Play Sequence As Action | World2D component using an <strong class="w2d">Animation Blueprint</strong> | <a href="{{ '/animation/sprite-and-sequence/animation-blueprints-variables-graphs-and-outputs/' | relative_url }}#interrupt-playback-with-an-action-slot">8.3 · Interrupt playback with an action slot</a> |
| Set IK Target · Set Slot Attachment | Spine component | <a href="{{ '/animation/spine/locomotion-with-blend-1d-forward-and-backward-movement/' | relative_url }}#aim-at-the-cursor">8.5 · Aim at the cursor</a> · <a href="{{ '/animation/spine/bones-slots-sockets-and-attaching-components/' | relative_url }}#switch-attachments-and-hide-slots">8.6 · Switch attachments and hide slots</a> |
| Get Area Bounds 2D · Set Camera Bounds | Area reference / camera | <a href="{{ '/cameras-and-map-views/following-a-target-offsets-smoothing-and-dead-zones/' | relative_url }}#clamp-the-view-to-a-room">4.2 · Clamp the view to a room</a> |
| World To Map · Map To World | World2D <strong class="w2d">Map View</strong> | <a href="{{ '/cameras-and-map-views/converting-between-screen-world-plane-and-map-coordinates/' | relative_url }}#convert-a-pointer-position">4.4 · Convert a pointer position</a> |

<h2 id="find-a-blueprint-event">Find a Blueprint event</h2>

| Event | When to use it | Guide |
| --- | --- | --- |
| On <strong class="w2d">Prefab</strong> Event | A Prefab script signals its controller | <a href="{{ '/prefabs/object-references-ids-and-metadata/' | relative_url }}#handle-one-exit-area">2.5 · Object References, Data &amp; Events</a> |
| On Prefab <strong class="ue">Actor</strong> Restored | An Actor reapplies its saved data | <a href="{{ '/prefabs/saving-instance-state-and-building-checkpoints/' | relative_url }}">2.7 · Instance State &amp; Checkpoints</a> |
| On Begin Overlap · On End Overlap · On Block | Two collision bodies meet or separate | <a href="{{ '/collision-and-movement/overlap-events-blocking-hits-and-swept-movement/' | relative_url }}#bind-contact-events">5.2 · Bind contact events</a> |
| On Jumped · On Landed | A movement body leaves or regains ground during a jump | <a href="{{ '/collision-and-movement/gravity-jump-speed-hold-time-and-estimated-height/' | relative_url }}#set-jump-height-and-hold-time">5.4 · Set jump height and hold time</a> |
| On Point Reached · On Destination Reached | A route node or roaming destination is reached | <a href="{{ '/navigation-and-route-following/authoring-points-routes-and-patrol-paths/' | relative_url }}#choose-route-traversal">10.2 · Choose route traversal</a> · <a href="{{ '/navigation-and-route-following/roaming-inside-a-shaped-or-painted-area/' | relative_url }}#roam-inside-an-area">10.3 · Roam inside an area</a> |
| On Sense Changed · On Target Detected · On Target Lost · On Target Forgotten | A sense, the combined target state or memory changes | <a href="{{ '/ai-perception/blueprint-events-per-sense-changes-and-overall-target-state/' | relative_url }}#remember-a-lost-target">11.3 · Remember a lost target</a> · <a href="{{ '/ai-perception/blueprint-events-per-sense-changes-and-overall-target-state/' | relative_url }}#choose-a-blueprint-event">11.3 · Choose a Blueprint event</a> |
| On Noise Heard | A listener hears a noise event | <a href="{{ '/ai-perception/sight-range-field-of-view-facing-and-occlusion/' | relative_url }}#emit-and-locate-noise">11.2 · Emit and locate noise</a> |
| On Sequence Notify · On Action Ended | A frame event fires or an action ends | <a href="{{ '/animation/sprite-and-sequence/' | relative_url }}#key-regions-sockets-and-notifications">8.2 · Key regions, sockets and notifications</a> · <a href="{{ '/animation/sprite-and-sequence/animation-blueprints-variables-graphs-and-outputs/' | relative_url }}#interrupt-playback-with-an-action-slot">8.3 · Interrupt playback with an action slot</a> |
| On <strong class="w2d">Image Region</strong> Mouse Enter · Mouse Leave · Clicked | The pointer enters, leaves or clicks artwork | <a href="{{ '/interaction-and-picking/selection-regions-and-hit-testing/' | relative_url }}#handle-hover-and-click-events">7.2 · Handle hover and click events</a> |
| On Area Entered · Stayed · Left | An Actor crosses or occupies an authored area | <a href="{{ '/interaction-and-picking/shaped-areas-geometry-anchors-bounds-and-infinite-rectangles/' | relative_url }}#detect-entry-stay-and-exit">7.3 · Detect entry, stay and exit</a> |
