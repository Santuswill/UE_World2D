---
title: "Tint, Opacity & Flash"
chapter: 3
order: 6
section: "3.6"
permalink: /rendering-and-visuals/tint-opacity-and-flash-color/
---

Use <strong class="w2d">Tint</strong> for the visual’s base color, <strong class="w2d">Opacity</strong> for its overall transparency, and Blueprint effects for changes that happen during play. Select the <strong class="w2d">World2D Component</strong> → <strong class="ue">Details</strong> → <strong class="w2d">World2DCommon</strong> for its starting Tint and Opacity.

## Color and opacity

<strong class="w2d">Tint</strong> multiplies the artwork’s color. <strong class="w2d">Opacity</strong> ranges from `0` (transparent) to `1` and multiplies both the texture’s alpha and Tint alpha. For a team-colored character, set the team color here and use a temporary flash for hit feedback.

## Fade or flash from Blueprint

| Task | Node on the visual component | Example |
| --- | --- | --- |
| Fade out or in | <strong class="w2d">Fade To</strong> | Set <strong class="w2d">Target Multiplier</strong> to `0` over `0.25` seconds to fade out. Fade back to `1` to restore the starting opacity. |
| Flash on damage | <strong class="w2d">Flash Color</strong> | Choose red, set <strong class="w2d">Duration</strong> to `0.1` seconds and <strong class="w2d">Flash Count</strong> to `3`. Set <strong class="w2d">Gap Duration</strong> for the pause between pulses. |
| Repeat until gameplay clears the effect | <strong class="w2d">Flash Color</strong>, <strong class="w2d">Stop Flash Color</strong> | Set <strong class="w2d">Flash Count</strong> to `0` to repeat. Call Stop Flash Color when the effect ends. If the flash includes attached visuals, enable <strong class="w2d">Include Attached</strong> when stopping it too. |
