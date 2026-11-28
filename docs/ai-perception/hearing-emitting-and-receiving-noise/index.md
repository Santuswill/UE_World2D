---
title: "Hearing: Emitting and Receiving Noise"
chapter: 11
order: 3
section: "11.3"
permalink: /ai-perception/hearing-emitting-and-receiving-noise/
---

Add Hearing on the listener and a hearing stimulus on the source. Call Emit Noise on the source when the noisy event actually happens, for example when a shot is fired. Playing an audio asset alone does not submit this gameplay signal.

Listen for On Noise Heard. Record the reported position so the guard can investigate where the noise happened even if the player moves away. Use Continuous Loudness for a source such as a running machine. Use a single emitted noise for an isolated impact.
