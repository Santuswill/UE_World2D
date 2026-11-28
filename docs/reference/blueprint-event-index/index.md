---
title: "Blueprint Event Index"
chapter: 14
order: 2
section: "14.2"
permalink: /reference/blueprint-event-index/
---

| Event | When to use it | Guide |
| --- | --- | --- |
| On <strong class="w2d">Prefab</strong> Event | A Prefab script signals its controller | <a href="{{ '/prefabs/prefab-graphs-object-events-and-instance-events/' | relative_url }}">2.10 · Prefab Graphs, Object Events &amp; Instance Events</a> |
| On Prefab <strong class="ue">Actor</strong> Restored | An Actor reapplies its saved data | <a href="{{ '/prefabs/saving-instance-state-and-building-checkpoints/' | relative_url }}">2.13 · Saving Instance State &amp; Building Checkpoints</a> |
| On Begin Overlap · On End Overlap · On Block | Two collision bodies meet or separate | <a href="{{ '/collision-and-movement/overlap-events-blocking-hits-and-swept-movement/' | relative_url }}">5.4 · Overlap Events, Blocking Hits &amp; Swept Movement</a> |
| On Jumped · On Landed | A movement body leaves or regains ground during a jump | <a href="{{ '/collision-and-movement/gravity-jump-speed-hold-time-and-estimated-height/' | relative_url }}">5.7 · Gravity, Jump Speed, Hold Time &amp; Estimated Height</a> |
| On Point Reached · On Destination Reached | A route node or roaming destination is reached | <a href="{{ '/navigation-and-route-following/following-a-route-once-loop-and-ping-pong/' | relative_url }}">10.4 · Following a Route: Once, Loop &amp; Ping-Pong</a> · <a href="{{ '/navigation-and-route-following/roaming-inside-a-shaped-or-painted-area/' | relative_url }}">10.6 · Roaming Inside a Shaped or Painted Area</a> |
| On Sense Changed · On Target Detected · On Target Lost · On Target Forgotten | A sense, the combined target state or memory changes | <a href="{{ '/ai-perception/detection-loss-memory-and-last-known-position/' | relative_url }}">11.5 · Detection, Loss, Memory &amp; Last Known Position</a> · <a href="{{ '/ai-perception/blueprint-events-per-sense-changes-and-overall-target-state/' | relative_url }}">11.6 · Blueprint Events: Per-Sense Changes &amp; Overall Target State</a> |
| On Noise Heard | A listener hears a noise event | <a href="{{ '/ai-perception/hearing-emitting-and-receiving-noise/' | relative_url }}">11.3 · Hearing: Emitting and Receiving Noise</a> |
| On Sequence Notify · On Action Ended | A frame event fires or an action ends | <a href="{{ '/animation/sprite-and-sequence/frame-specific-regions-sockets-and-notifications/' | relative_url }}">8.2.3 · Frame-Specific Regions, Sockets &amp; Notifications</a> · <a href="{{ '/animation/sprite-and-sequence/one-shot-sequences-action-slots-priority-and-interruption/' | relative_url }}">8.2.7 · One-Shot Sequences: Action Slots, Priority &amp; Interruption</a> |
| On <strong class="w2d">Image Region</strong> Mouse Enter · Mouse Leave · Clicked | The pointer enters, leaves or clicks artwork | <a href="{{ '/interaction-and-picking/mouse-enter-leave-click-and-hover-highlight/' | relative_url }}">7.4 · Mouse Enter, Leave, Click &amp; Hover Highlight</a> |
| On Area Entered · Stayed · Left | An Actor crosses or occupies an authored area | <a href="{{ '/interaction-and-picking/area-enter-stay-and-leave-reference-point-or-collision-shape/' | relative_url }}">7.7 · Area Enter, Stay &amp; Leave: Reference Point or Collision Shape</a> |
