---
title: "Sprite and Sequence Sockets & Attachments"
chapter: 2
order: 9
section: "2.9"
permalink: /rendering-and-visuals/sprite-and-sequence-sockets-and-attachments/
---

Open the Sprite and add a named socket where the hand meets a held item. Attach the item’s component to the character’s World2D component and choose the socket. Keep the item’s local offset at zero for the first test. Its pivot should land on the socket.

For a Sequence, key the socket on frames where the hand moves. Play slowly and watch the attachment through the loop. If it stays in the right position but appears behind the body, check the socket’s draw-in-front setting. A shared Socket Set helps related animations keep the same attachment names.

<p class="illustration" id="fig-2.9-01" lang="zh-CN"><code class="figure-id">FIG-2.9-01</code> （建议配图：在手部 socket 的预览中保留附属物，标出 socket 名称和当前帧。）</p>
