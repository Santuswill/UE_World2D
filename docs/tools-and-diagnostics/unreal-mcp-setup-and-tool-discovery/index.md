---
title: "Unreal MCP: Setup & Tool Discovery"
chapter: 12
order: 6
section: "12.6"
permalink: /tools-and-diagnostics/unreal-mcp-setup-and-tool-discovery/
---

In an editor project with World2D enabled, enable Unreal MCP and All Toolsets and restart the editor. Start the local MCP server from its settings or with <code>ModelContextProtocol.StartServer</code> in the editor console.

Connect the client to that editor. Discover the World2D toolset with <code>list_toolsets</code>, then read its tool descriptions with <code>describe_toolset</code>. If registration changed, use <code>ModelContextProtocol.RefreshTools</code> and list again. Start with a read-only inspection of a known <strong class="w2d">Prefab</strong> to confirm you reached the intended project.
