---
title: "Global Lighting & Scene Brightness"
chapter: 9
order: 1
section: "9.1"
permalink: /lighting/global-lighting-and-scene-brightness/
---

Set the scene’s global lighting before placing local lights. In <strong class="ue">Project Settings</strong> → Plugins → World2D, inspect Lighting Defaults. Choose a neutral receiver, such as a white Image, so its own <strong class="w2d">Tint</strong> does not hide the change you are making.

Lower global intensity until unlit areas have the intended brightness. Use the same receiver to compare inside and outside a lighting region. If a particular layer stays bright while the others darken, inspect that layer’s lighting response and the object’s emissive contribution.
