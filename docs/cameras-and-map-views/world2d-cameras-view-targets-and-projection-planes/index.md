---
title: "World2D Cameras, View Targets & Projection Planes"
chapter: 4
order: 1
section: "4.1"
permalink: /cameras-and-map-views/world2d-cameras-view-targets-and-projection-planes/
---

In <code class="name">BP_FirstScenePawn</code>, select the camera you set up in Getting Started. For a new character, add a <strong class="w2d">World2D Camera</strong> component to a controlled <strong class="ue">Pawn</strong> or use a World2D Camera <strong class="ue">Actor</strong> for an independent shot. Select the plane that matches the scene. Turn on Auto Activate When Possessed for a player-owned camera, or activate the desired camera from <strong class="ue">Blueprint</strong>.

In Play, query Get Active World2D Camera before tuning the view. If changing Ortho Width has no effect, you may be editing an inactive camera. Use Blend To World2D Camera for a transition and Restore Previous World2D Camera to return from a temporary view.
