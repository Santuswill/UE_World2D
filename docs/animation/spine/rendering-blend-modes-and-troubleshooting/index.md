---
title: "Rendering, Blend Modes & Troubleshooting"
chapter: 8
order: 22
section: "8.3.10"
permalink: /animation/spine/rendering-blend-modes-and-troubleshooting/
---

A Spine skeleton may draw several slots with different blend modes in the same pose. Test a frame that includes the ordinary body and an additive flash together. If the body disappears only during a shot, inspect that frame’s active attachments, page textures and blend modes.

Use Get Render Diagnostics or Dump Render Diagnostics on the component. Check the effective skeleton, export/runtime match and Last Error before changing material or gameplay code. Compare with the same clip in the skeleton preview, then with the character’s actual animation tracks in Play.
