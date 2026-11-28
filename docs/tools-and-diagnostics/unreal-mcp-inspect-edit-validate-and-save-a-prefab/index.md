---
title: "Unreal MCP: Inspect, Edit, Validate & Save a Prefab"
chapter: 12
order: 7
section: "12.7"
permalink: /tools-and-diagnostics/unreal-mcp-inspect-edit-validate-and-save-a-prefab/
---

Use ListPrefabTypes to discover the available object classes. Call InspectPrefab with the asset path and inspect the existing object IDs. Submit a small EditPrefab batch, such as creating a Point and setting its label. Keep the returned ID for later calls.

Run ValidatePrefab with compilation enabled. Check the compile status and the issue list as well as whether the call itself succeeded. Use the editor’s asset-saving tool to save, then inspect the asset again. AddPrefabEvent and AddPrefabReferenceNode can place nodes when a graph is needed. They do not wire up the rest of the gameplay for you.
