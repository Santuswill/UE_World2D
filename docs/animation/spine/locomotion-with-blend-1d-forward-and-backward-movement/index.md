---
title: "Spine Locomotion, Tracks & Aim"
chapter: 8
order: 5
section: "8.5"
permalink: /animation/spine/locomotion-with-blend-1d-forward-and-backward-movement/
---

Keep locomotion on the base track. Supply signed speed, grounded state and the aim target from the character Blueprint.

<h2 id="blend-forward-and-backward-motion">Blend forward and backward motion</h2>

Open the skeleton asset’s <strong class="w2d">Blend 1D</strong> page. Create a speed axis and add samples for backward motion, idle and forward motion. Put backward speed below zero and forward speed above zero. Preview intermediate values and tune sample play rates until a planted foot stays close to the same ground point.

Feed the blend signed speed relative to the character’s facing. Moving left while looking right gives a negative value. Moving left while looking left gives a positive value. A speed magnitude alone loses this distinction. Test backing away while keeping the mouse on a fixed target.

<p class="illustration" id="fig-8.3.4-01" lang="zh-CN"><code class="figure-id">FIG-8.3.4-01</code> （建议配图：展开 Blend 1D 速度轴，标出后退、待机、前进三个样本的位置。）</p>

<h2 id="handle-airborne-and-death-states">Handle airborne and death states</h2>

Use a grounded state for the locomotion blend and an airborne state for jump or fall. Drive the transition from the movement body’s grounded state. Keep the collision root as the position reference when the artwork changes pose.

Give death a transition with priority over locomotion. Play a non-looping death clip and leave the state active so the final pose remains visible. Gate attacks and movement in gameplay too. Test death while standing, in midair and during a shot to catch a competing upper track.

<p class="illustration" id="fig-8.3.5-01" lang="zh-CN"><code class="figure-id">FIG-8.3.5-01</code> （建议配图：展示 Grounded、Airborne 和 Death 三个状态及 Death 的非循环设置。）</p>

<h2 id="layer-aiming-and-firing">Layer aiming and firing</h2>

Put locomotion on the base track. Play the aim or firing clip on a higher track that keys the upper body. The lower body can keep walking while the higher track changes the arm. A full-body firing clip can also change the legs if it keys those bones.

Set the firing track to play once. Clear or fade that track when it finishes so the aim pose can take over. Use a track’s alpha to tune its contribution. Fire while running and watch the feet through several consecutive shots.

<figure class="guide-figure">
  <a href="{{ '/assets/images/concepts/animation-tracks.png' | relative_url }}"><img src="{{ '/assets/images/concepts/animation-tracks.png' | relative_url }}" alt="A short firing clip occupies the upper track while a walk cycle runs continuously on the base track." width="590" height="196" loading="lazy"></a>
  <figcaption>The firing clip can finish without restarting the walk cycle.</figcaption>
</figure>

<h2 id="aim-at-the-cursor">Aim at the cursor</h2>

Convert the cursor position through the active World2D camera to a point on the character’s plane. Call Set IK Target with the exported constraint name and the world-space point. The function targets an existing IK constraint. Look up the name in the skeleton rather than guessing the name of the hand bone.

Get the muzzle’s world position, subtract it from the aim point and normalize that direction for the shot. Use the same direction for the projectile’s initial rotation and movement. Aim above, below and behind the character to test both facings.

<p class="illustration" id="fig-8.3.7-01" lang="zh-CN"><code class="figure-id">FIG-8.3.7-01</code> （建议配图：显示鼠标转世界位置并传给 Set IK Target 的节点，保留约束名。）</p>
