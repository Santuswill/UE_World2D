---
title: World2D for Unreal Engine
permalink: /
---

<figure class="guide-figure">
  <img src="{{ '/assets/images/world2d-promo.png' | relative_url }}" width="1920" height="1080" fetchpriority="high" alt="World2D artwork showing a mountain temple, a farming village, platforming, side-scrolling combat, and a tactical grid battle.">
</figure>

World2D gives Unreal Engine a dedicated 2D rendering pipeline. It draws sprites, tiles, and animated characters directly in the game viewport, with control over layers, draw order, lighting, and occlusion.

The <strong class="w2d">Prefab Editor</strong> is where you build a scene. Place artwork, Actors, and interactive regions together, then use <strong class="ue">Blueprint</strong> to animate characters, move them through the scene, and give them routes and senses. These systems share the same 2D world and work with Unreal Actors and components across side-scrolling action games, top-down adventures, roguelikes, and strategy games.

<p><a class="start-link" href="{{ '/getting-started/' | relative_url }}">Getting Started →</a> · <a href="https://www.fab.com/listings/ca9a2811-b2dd-4c13-a273-e23152d042ea">Get World2D on Fab</a></p>

<h2 id="key-features"><span id="browse-by-system">Key Features</span></h2>

### Dedicated 2D Rendering

- [**UI Materials**]({{ '/rendering-and-visuals/the-world2d-component-and-its-visual-sources/' | relative_url }}#draw-an-image-with-a-ui-material) — Draw an Image with a UI material and animate its parameters from Blueprint.
- [**Line Component**]({{ '/rendering-and-visuals/drawing-paths-with-the-line-component/' | relative_url }}) — Draw paths through local points with a solid color or a repeating material.
- <a href="{{ '/rendering-and-visuals/' | relative_url }}"><strong class="w2d">2D Rendering Pipeline</strong></a> — Draw sprites, tiles, and animated characters directly in the game viewport.
- <a href="{{ '/rendering-and-visuals/layers-sorting-and-draw-order/' | relative_url }}"><strong class="w2d">Draw Order &amp; Occlusion</strong></a> — Control visibility with layers, sorting rules, and painted occlusion regions.
- <a href="{{ '/cameras-and-map-views/' | relative_url }}"><strong class="w2d">Cameras &amp; Minimaps</strong></a> — Frame the action and show the same world in a live minimap.
- <a href="{{ '/rendering-and-visuals/building-a-multi-layer-parallax-background/' | relative_url }}"><strong class="w2d">Scrolling Backgrounds</strong></a> — Build seamless parallax layers with repeating textures.
- <a href="{{ '/lighting/' | relative_url }}"><strong class="w2d">2D Lighting</strong></a> — Light scenes with ambient light, local lights, shadows, and emissive artwork.

### Integrated 2D Development

- <a href="{{ '/prefabs/' | relative_url }}"><strong class="w2d">Prefab Editor</strong></a> — Compose reusable levels from artwork, Actors, and interactive regions.
- <a href="{{ '/collision-and-movement/' | relative_url }}"><strong class="w2d">Collision &amp; Movement</strong></a> — Build top-down movement, side-view jumps, and one-way platforms.
- <a href="{{ '/tiles-and-terrain/' | relative_url }}"><strong class="w2d">Tiles &amp; Terrain</strong></a> — Paint maps with terrain rules, weighted variations, and per-tile collision.
- <a href="{{ '/animation/sprite-and-sequence/' | relative_url }}"><strong class="w2d">Animation</strong></a> — Drive directional sprites, blends, state machines, and one-shot actions from Blueprints.
- <a href="{{ '/animation/spine/' | relative_url }}"><strong class="w2d">Spine Support</strong></a> — Blend skeletal animations, layer actions, and attach equipment with World2DSpine.
- <a href="{{ '/navigation-and-route-following/' | relative_url }}"><strong class="w2d">Navigation</strong></a> &amp; <a href="{{ '/ai-perception/' | relative_url }}"><strong class="w2d">Perception</strong></a> — Give characters patrol routes, roaming areas, sight, and hearing.
- <a href="{{ '/prefabs/saving-instance-state-and-building-checkpoints/' | relative_url }}"><strong class="w2d">Checkpoints</strong></a> — Save and restore Prefab instance state, including collected items and defeated enemies.

## Explore the Examples

<a href="{{ '/example-project/platformer-tile-collision-gravity-flight-and-checkpoints/' | relative_url }}">Platformer</a> · <a href="{{ '/example-project/roguelike-waves-pickups-upgrades-and-minimap/' | relative_url }}">Roguelike</a> · <a href="{{ '/example-project/detective-story-image-regions-evidence-data-and-cursor-lighting/' | relative_url }}">Detective Story</a> · <a href="{{ '/example-project/spine-demo-locomotion-layered-aiming-weapons-and-enemy-senses/' | relative_url }}">Spine</a>

Find a Blueprint call in the <a href="{{ '/reference/blueprint-node-index/' | relative_url }}">node index</a> or a notification in the <a href="{{ '/reference/blueprint-node-index/' | relative_url }}#find-a-blueprint-event">event index</a>. For skeletal animation, check <a href="{{ '/animation/spine/' | relative_url }}#import-a-matching-skeleton-and-atlas">Spine exports and runtime availability</a>.
