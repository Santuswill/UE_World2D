---
title: "Slot Visibility, Weapon Attachments & Switching Visuals"
chapter: 8
order: 21
section: "8.3.9"
permalink: /animation/spine/slot-visibility-weapon-attachments-and-switching-visuals/
---

Use Set Slot Attachment with an existing slot and attachment name to replace a built-in piece. Pass an empty attachment name to hide that slot. Clear Slot Override returns control to the skeleton’s normal animation and skin setup.

For two external pistols, hide the built-in pistol once and attach a World2D visual to a hand socket. Change its image or Sprite when the player equips a different gun. Set each image’s pivot at the grip and verify its muzzle point after switching.
