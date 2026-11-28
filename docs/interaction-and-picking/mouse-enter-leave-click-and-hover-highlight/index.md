---
title: "Mouse Enter, Leave, Click & Hover Highlight"
chapter: 10
order: 4
section: "10.4"
permalink: /interaction-and-picking/mouse-enter-leave-click-and-hover-highlight/
---

On the <strong class="w2d">Prefab</strong> instance, bind On <strong class="w2d">Image Region</strong> Mouse Enter, On Image Region Mouse Leave and On Image Region Clicked as needed. A click requires pressing and releasing the same button on the same active region. Pressing inside and releasing outside should cancel it.

Enable Highlight On Hover on the intended region and give the highlight a visible style. Enter and leave across an uncovered edge first. If events arrive but the artwork looks unchanged, check the runtime highlight permission and style rather than enlarging the hit area.
