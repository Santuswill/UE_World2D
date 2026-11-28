---
title: "Spine Equipment & Rendering"
chapter: 8
order: 6
section: "8.6"
permalink: /animation/spine/bones-slots-sockets-and-attaching-components/
---

Use sockets for external components and slots for artwork drawn by the skeleton. Inspect the component’s diagnostics when a pose loses artwork.

<h2 id="attach-a-component-to-a-socket">Attach a component to a socket</h2>

A bone supplies a transform. A slot determines where an attachment is drawn. A socket gives gameplay components a named attachment point, such as Muzzle. In the skeleton editor, parent the socket to the desired bone or slot, then tune its offset while the animation plays.

In the <strong class="ue">Actor</strong> <strong class="ue">Blueprint</strong>, put the child under the Spine component and use its native Parent Socket picker. Choose the entry by socket name. Compile, play a firing clip and confirm the child follows. If the picker is empty, verify that the component resolves a skeleton in its active animation mode.

<p class="illustration" id="fig-8.3.8-01" lang="zh-CN"><code class="figure-id">FIG-8.3.8-01</code> （建议配图：骨架中 Muzzle 的父级和偏移，以及子组件 Details 的 Parent Socket 下拉项。）</p>

<h2 id="switch-attachments-and-hide-slots">Switch attachments and hide slots</h2>

Use Set Slot Attachment with an existing slot and attachment name to replace a built-in piece. Pass an empty attachment name to hide that slot. Clear Slot Override returns control to the skeleton’s normal animation and skin setup.

For two external pistols, hide the built-in pistol once and attach a World2D visual to a hand socket. Change its image or Sprite when the player equips a different gun. Set each image’s pivot at the grip and verify its muzzle point after switching.

<h2 id="inspect-blend-modes-and-render-errors">Inspect blend modes and render errors</h2>

A Spine skeleton may draw several slots with different blend modes in the same pose. Test a frame that includes the ordinary body and an additive flash together. If the body disappears only during a shot, inspect that frame’s active attachments, page textures and blend modes.

Use Get Render Diagnostics or Dump Render Diagnostics on the component. Check the effective skeleton, export/runtime match and Last Error before changing material or gameplay code. Compare with the same clip in the skeleton preview, then with the character’s actual animation tracks in Play.
