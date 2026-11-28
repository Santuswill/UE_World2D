---
title: "Unreal MCP & Prefab Editing"
chapter: 12
order: 4
section: "12.4"
permalink: /tools-and-diagnostics/unreal-mcp-setup-and-tool-discovery/
---

Connect the MCP client to the editor project, discover its World2D tools and validate each saved Prefab change.

<h2 id="connect-and-discover-tools">Connect and discover tools</h2>

In an editor project with World2D enabled, enable Unreal MCP and All Toolsets and restart the editor. Start the local MCP server from its settings or with <code>ModelContextProtocol.StartServer</code> in the editor console.

Connect the client to that editor. Discover the World2D toolset with <code>list_toolsets</code>, then read its tool descriptions with <code>describe_toolset</code>. If registration changed, use <code>ModelContextProtocol.RefreshTools</code> and list again. Start with a read-only inspection of a known <strong class="w2d">Prefab</strong> to confirm you reached the intended project.

<h2 id="inspect-edit-and-save-a-prefab">Inspect, edit and save a Prefab</h2>

| Operation | Tool | What to check |
| --- | --- | --- |
| Discover available Prefab object classes | `ListPrefabTypes` | Choose a type registered in this editor session. |
| Find objects and their current IDs | `InspectPrefab` | Supply the asset path and identify the intended placement. |
| Change the layout | `EditPrefab` | Submit a small batch, such as adding a Point and setting its label. Keep the returned ID. |
| Add graph nodes | `AddPrefabEvent` or `AddPrefabReferenceNode` | Use the object ID, then complete the gameplay wiring in the graph. |
| Check the result | `ValidatePrefab` | Enable compilation and read both the compile status and issue list. |

Save with the editor’s asset-saving tool, then inspect the Prefab again to verify the saved object and its fields.
