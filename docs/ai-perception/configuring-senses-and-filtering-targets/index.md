---
title: "Configuring Senses & Filtering Targets"
chapter: 11
order: 4
section: "11.4"
permalink: /ai-perception/configuring-senses-and-filtering-targets/
---

Each sense has its own config. Put sight range and angle in Sight and hearing range in Hearing. Set shared restrictions, including target tags and faction relationships, on the listener. Make sure the target qualifies as friendly, neutral or hostile according to your chosen filters.

At runtime, read a config, change the returned value and pass it to Update Sense Config. Use Add Sense Config for a missing entry and Set Sense Enabled for a temporary change. Test by disabling hearing while leaving the player in plain sight.
