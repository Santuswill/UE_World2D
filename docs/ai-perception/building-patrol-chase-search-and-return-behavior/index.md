---
title: "Building Patrol, Chase, Search & Return Behavior"
chapter: 11
order: 7
section: "11.7"
permalink: /ai-perception/building-patrol-chase-search-and-return-behavior/
---

Start the guard on a Ping-Pong patrol. On detection, cancel its patrol request and start a move toward the detected <strong class="ue">Actor</strong>. While chasing, keep the latest observed position. On loss, send the guard to that position and give the search a short timeout.

If the player is detected again, return to chase. Otherwise rejoin the patrol using Nearest Position. When the player dies, clear the target and resume patrol explicitly. Check the old move’s request ID so its late completion cannot restart the wrong behavior.
