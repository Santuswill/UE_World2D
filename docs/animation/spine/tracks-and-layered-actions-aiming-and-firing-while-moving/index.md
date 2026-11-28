---
title: "Tracks & Layered Actions: Aiming and Firing While Moving"
chapter: 8
order: 18
section: "8.3.6"
permalink: /animation/spine/tracks-and-layered-actions-aiming-and-firing-while-moving/
---

Put locomotion on the base track. Play the aim or firing clip on a higher track that keys the upper body. The lower body can keep walking while the higher track changes the arm. A full-body firing clip can also change the legs if it keys those bones.

Set the firing track to play once. Clear or fade that track when it finishes so the aim pose can take over. Use a track’s alpha to tune its contribution. Fire while running and watch the feet through several consecutive shots.

<figure class="guide-figure">
  <a href="{{ '/assets/images/concepts/animation-tracks.png' | relative_url }}"><img src="{{ '/assets/images/concepts/animation-tracks.png' | relative_url }}" alt="A short firing clip occupies the upper track while a walk cycle runs continuously on the base track." width="590" height="196" loading="lazy"></a>
  <figcaption>The firing clip can finish without restarting the walk cycle.</figcaption>
</figure>
