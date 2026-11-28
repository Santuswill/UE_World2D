---
title: "Detection Events, Memory & Behavior"
chapter: 11
order: 3
section: "11.3"
permalink: /ai-perception/blueprint-events-per-sense-changes-and-overall-target-state/
---

Use per-sense events for individual observations and target-level events for the guard’s overall behavior.

<h2 id="choose-a-blueprint-event">Choose a Blueprint event</h2>

Bind events on the guard’s <strong class="w2d">World2D Perception</strong> component. Use the target Actor and sense information from the event when updating the guard’s state.

| Event | When it fires | Typical handler |
| --- | --- | --- |
| On Sense Changed | An individual sense starts or stops contributing. | Record whether the guard currently sees or hears this target. |
| On Target Detected | The first sense detects the target. | Start tracking the Actor. |
| On Target Lost | The last active sense loses the target. | Move toward the last known position. |
| On Target Forgotten | The remembered target expires. | Clear the search target and resume patrol. |

If sight drops while hearing remains active, the per-sense change can occur without a target-loss event.

<figure class="guide-figure">
  <a href="{{ '/assets/images/concepts/sense-events.png' | relative_url }}"><img src="{{ '/assets/images/concepts/sense-events.png' | relative_url }}" alt="Sight and hearing overlap in time. Overall detection begins with the first sense and ends only after both senses lose the target." width="620" height="218" loading="lazy"></a>
  <figcaption>Losing sight does not end overall detection while hearing still contributes.</figcaption>
</figure>

<h2 id="remember-a-lost-target">Remember a lost target</h2>

Current detection and memory answer different questions. When the guard sees the player, store the last known position. When all senses lose the player, start a search at that stored point. Memory Time controls how long a lost target can remain known. Set it to zero if losing the last sense should also forget the target immediately.

Let the player step behind a wall and move elsewhere silently. The search should still point at the last successful observation. Read Get <strong class="ue">Actor</strong> Perception to see individual sense records. Handle On Target Forgotten when you want to discard the search target entirely.

<h2 id="switch-between-patrol-chase-and-search">Switch between patrol, chase and search</h2>

Start the guard on a Ping-Pong patrol. On detection, cancel its patrol request and start a move toward the detected <strong class="ue">Actor</strong>. While chasing, keep the latest observed position. On loss, send the guard to that position and give the search a short timeout.

If the player is detected again, return to chase. Otherwise rejoin the patrol using Nearest Position. When the player dies, clear the target and resume patrol explicitly. Check the old move’s request ID so its late completion cannot restart the wrong behavior.
