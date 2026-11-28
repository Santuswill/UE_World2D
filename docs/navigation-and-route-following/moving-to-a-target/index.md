---
title: "Moving to a Target"
chapter: 10
order: 3
section: "10.3"
permalink: /navigation-and-route-following/moving-to-a-target/
---

Use World2D AI Move To when the destination is a world location or another <strong class="ue">Actor</strong>. Use World2D AI Move To 2D when you already have a plane-space position. Supply the moving agent and an acceptance radius that makes sense for its size.

Send the request once when the destination changes. Use the success and failure outputs to decide what happens next. For a chase, pass the target Actor so the move can track it. Reissuing the request every Tick can replace the task before it finishes.
