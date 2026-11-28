---
title: "Blueprint Events: Per-Sense Changes & Overall Target State"
chapter: 11
order: 6
section: "11.6"
permalink: /ai-perception/blueprint-events-per-sense-changes-and-overall-target-state/
---

Use On Sense Changed to tell which sense started or stopped contributing. Use On Target Detected for the transition from no active sense to at least one. On Target Lost fires when the last active sense drops the target.

For a test, let the guard both see and hear a moving target. Break line of sight while the target still makes noise. Sight can turn off while the guard still tracks the target through hearing. Put a chase-to-search transition on the overall loss event if either sense should sustain the chase.

<figure class="guide-figure">
  <a href="{{ '/assets/images/concepts/sense-events.png' | relative_url }}"><img src="{{ '/assets/images/concepts/sense-events.png' | relative_url }}" alt="Sight and hearing overlap in time. Overall detection begins with the first sense and ends only after both senses lose the target." width="620" height="218" loading="lazy"></a>
  <figcaption>Losing sight does not end overall detection while hearing still contributes.</figcaption>
</figure>
