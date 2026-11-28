---
title: World2D for Unreal Engine
permalink: /
---

World2D brings a dedicated 2D rendering pipeline and an integrated 2D game development toolkit to Unreal Engine. Its renderer draws artwork directly in the game viewport, giving you control over layers, draw order, lighting, and occlusion.

Build levels in the <strong class="w2d">Prefab Editor</strong>, animate characters, define how they move and collide, and give them routes and senses through <strong class="ue">Blueprint</strong>. These systems share the same 2D world and work with Unreal Actors and components across side-scrolling action games, top-down adventures, roguelikes, and strategy games.

<p><a class="start-link" href="{{ '/getting-started/' | relative_url }}">Getting Started →</a></p>

## Key Features

### Dedicated 2D Rendering

- <strong class="w2d">2D Rendering Pipeline</strong> — Draw sprites, tiles, and animated characters directly in the game viewport.
- <strong class="w2d">Draw Order & Occlusion</strong> — Control visibility with layers, sorting rules, and painted occlusion regions.
- <strong class="w2d">2D Lighting</strong> — Light scenes with ambient light, local lights, shadows, and emissive artwork.
- <strong class="w2d">Scrolling Backgrounds</strong> — Build seamless parallax layers with repeating textures.

### Integrated 2D Development

- <strong class="w2d">Prefab Editor</strong> — Compose reusable levels from artwork, Actors, and interactive regions.
- <strong class="w2d">Tiles & Terrain</strong> — Paint maps with terrain rules, weighted variations, and per-tile collision.
- <strong class="w2d">Animation</strong> — Drive directional sprites, blends, state machines, and one-shot actions from Blueprints.
- <strong class="w2d">Spine Support</strong> — Blend skeletal animations, layer actions, and attach equipment with World2DSpine.
- <strong class="w2d">Collision & Movement</strong> — Build top-down movement, side-view jumps, and one-way platforms.
- <strong class="w2d">Navigation & Perception</strong> — Give characters patrol routes, roaming areas, sight, and hearing.
- <strong class="w2d">Cameras & Minimaps</strong> — Frame the action and show the same world in a live minimap.
- <strong class="w2d">Checkpoints</strong> — Save and restore Prefab instance state, including collected items and defeated enemies.

## Browse by System

Start with <code class="name">PF_FirstScene</code> from Getting Started. Open it again in Prefabs to learn the editor, then use the same floor, wall and player to try rendering, camera follow and collision.

- <a href="{{ '/getting-started/' | relative_url }}">1. Getting Started</a>
- <a href="{{ '/prefabs/' | relative_url }}">2. Prefabs</a>
- <a href="{{ '/rendering-and-visuals/' | relative_url }}">3. Rendering &amp; Visuals</a>
- <a href="{{ '/cameras-and-map-views/' | relative_url }}">4. Cameras &amp; Map Views</a>
- <a href="{{ '/collision-and-movement/' | relative_url }}">5. Collision &amp; Movement</a>
- <a href="{{ '/tiles-and-terrain/' | relative_url }}">6. Tiles &amp; Terrain</a>
- <a href="{{ '/interaction-and-picking/' | relative_url }}">7. Interaction &amp; Picking</a>
- <a href="{{ '/animation/' | relative_url }}">8. Animation</a>
- <a href="{{ '/lighting/' | relative_url }}">9. Lighting</a>
- <a href="{{ '/navigation-and-route-following/' | relative_url }}">10. Navigation &amp; Route Following</a>
- <a href="{{ '/ai-perception/' | relative_url }}">11. AI Perception</a>
- <a href="{{ '/tools-and-diagnostics/' | relative_url }}">12. Tools &amp; Diagnostics</a>
- <a href="{{ '/example-project/' | relative_url }}">13. Example Project</a>
- <a href="{{ '/reference/' | relative_url }}">14. Reference</a>

## Explore the Examples

<a href="{{ '/example-project/platformer-tile-collision-gravity-flight-and-checkpoints/' | relative_url }}">Platformer</a> · <a href="{{ '/example-project/roguelike-waves-pickups-upgrades-and-minimap/' | relative_url }}">Roguelike</a> · <a href="{{ '/example-project/detective-story-image-regions-evidence-data-and-cursor-lighting/' | relative_url }}">Detective Story</a> · <a href="{{ '/example-project/spine-demo-locomotion-layered-aiming-weapons-and-enemy-senses/' | relative_url }}">Spine</a>

Find a Blueprint call in the <a href="{{ '/reference/blueprint-node-index/' | relative_url }}">node index</a> or a notification in the <a href="{{ '/reference/blueprint-event-index/' | relative_url }}">event index</a>. For skeletal animation, check <a href="{{ '/animation/spine/extension-setup-supported-versions-and-asset-import/' | relative_url }}">Spine exports and runtime availability</a>.
