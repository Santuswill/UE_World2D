---
title: "Assets, Components & Prefab Objects"
chapter: 14
order: 2
section: "14.2"
permalink: /reference/asset-and-component-index/
---

Use the first table to locate the asset or component that owns a setting. Use the second to choose an object to place inside a Prefab.

<h2 id="find-an-asset-or-component">Find an asset or component</h2>

| Asset or component | What it owns | Guide |
| --- | --- | --- |
| <strong class="w2d">World2D Component</strong> · Sprite | A visible source / reusable picture definition | <a href="{{ '/rendering-and-visuals/the-world2d-component-and-its-visual-sources/' | relative_url }}#source-type-menu">3.1 · Source Type menu</a> · <a href="{{ '/rendering-and-visuals/images-sprites-and-source-regions/' | relative_url }}">3.2 · World2D Sprite Assets</a> |
| World2D Line Component | An open path, its width, tint and optional UI material | [3.8 · Draw a path]({{ '/rendering-and-visuals/drawing-paths-with-the-line-component/' | relative_url }}) |
| Sequence · Directional Animation | Ordered frames / a set of facings | <a href="{{ '/animation/sprite-and-sequence/' | relative_url }}#import-atlas-frames-or-separate-images">8.2 · Import atlas frames or separate images</a> · <a href="{{ '/animation/sprite-and-sequence/' | relative_url }}#play-a-sequence-or-directional-animation">8.2 · Play a sequence or directional animation</a> |
| <strong class="w2d">Animation Blueprint</strong> · configuration instance | Playback logic / exposed parameter overrides | <a href="{{ '/animation/sprite-and-sequence/animation-blueprints-variables-graphs-and-outputs/' | relative_url }}#connect-a-pose-to-output">8.3 · Connect a pose to Output</a> · <a href="{{ '/animation/sprite-and-sequence/animation-blueprints-variables-graphs-and-outputs/' | relative_url }}#create-an-animation-blueprint-instance">8.3 · Create and use an Animation Blueprint Instance</a> |
| World2D <strong class="w2d">Prefab</strong> | Hierarchy, layout and local events | <a href="{{ '/prefabs/prefab-assets-placements-and-runtime-instances/' | relative_url }}">2.1 · Prefab Assets &amp; Instances</a> |
| <strong class="w2d">TileSet</strong> · <strong class="w2d">Tile Palette</strong> · Terrain Set | Definitions, brushes and neighbor rules | <a href="{{ '/tiles-and-terrain/from-source-art-to-a-painted-tile-layer/' | relative_url }}#create-a-tileset-and-layer">6.2 · Create a Tile Set from an atlas</a> · <a href="{{ '/tiles-and-terrain/tile-palettes-brushes-and-per-brush-overrides/' | relative_url }}#create-brushes-and-placement-overrides">6.3 · Build a palette and set brush overrides</a> · <a href="{{ '/tiles-and-terrain/random-tiles-candidates-weights-and-preview/' | relative_url }}#match-terrain-neighbors">6.4 · Mark tile centers, edges and corners</a> |
| <strong class="w2d">World2D Collision</strong> · <strong class="w2d">World2D Movement</strong> | Physical shape and motion | <a href="{{ '/collision-and-movement/setting-up-a-moving-body/' | relative_url }}#build-a-moving-body">5.1 · Build a moving body</a> |
| Perception · Perception Stimulus | Listener and detectable source | <a href="{{ '/ai-perception/setting-up-a-listener-and-a-stimulus/' | relative_url }}#register-a-listener-and-target">11.1 · Register a listener and target</a> |
| <strong class="w2d">World2D Light</strong> · Light Preset | Light in the scene and reusable settings | <a href="{{ '/lighting/local-lights-color-intensity-radius-and-falloff/' | relative_url }}#choose-a-light-shape-and-falloff">9.2 · Choose a light shape and falloff</a> · <a href="{{ '/lighting/local-lights-color-intensity-radius-and-falloff/' | relative_url }}#reuse-a-light-preset">9.2 · Reuse a light preset</a> |
| <strong class="w2d">World2D Camera</strong> · <strong class="w2d">Map View</strong> · Map Marker | Player view, map widget and point symbol | <a href="{{ '/cameras-and-map-views/world2d-cameras-view-targets-and-projection-planes/' | relative_url }}#activate-a-camera">4.1 · Activate a camera</a> · <a href="{{ '/cameras-and-map-views/adding-a-map-view-to-a-widget/' | relative_url }}#add-a-map-view">4.5 · Add a Map View</a> · <a href="{{ '/cameras-and-map-views/adding-a-map-view-to-a-widget/' | relative_url }}#attach-a-map-marker">4.5 · Attach a map marker</a> |
| Spine skeleton asset · World2DSpine component | Skeletal art and its playback instance | <a href="{{ '/animation/spine/' | relative_url }}#import-a-matching-skeleton-and-atlas">8.4 · Import a matching skeleton and atlas</a> · <a href="{{ '/animation/spine/' | relative_url }}#choose-direct-playback-or-a-graph">8.4 · Choose direct playback or a graph</a> |

<h2 id="choose-a-prefab-object-type">Choose a Prefab object type</h2>

| Object in the <strong class="w2d">Prefab</strong> | Use it for | Guide |
| --- | --- | --- |
| Group · <strong class="ue">Actor</strong> · Prefab | Organize children, place gameplay logic or reuse a layout | <a href="{{ '/prefabs/choosing-a-prefab-object-type/' | relative_url }}">2.3 · Prefab Object Types &amp; Hierarchy</a> · <a href="{{ '/prefabs/public-parameters-and-per-instance-overrides/' | relative_url }}#place-a-child-layout">2.4 · Parameter Overrides &amp; Nested Prefabs</a> |
| Image · Sprite · Sequence | A single picture, authored artwork or frame animation | <a href="{{ '/rendering-and-visuals/images-sprites-and-source-regions/' | relative_url }}">3.2 · World2D Sprite Assets</a> · <a href="{{ '/animation/sprite-and-sequence/' | relative_url }}#import-atlas-frames-or-separate-images">8.2 · Import atlas frames or separate images</a> |
| Tiled Texture · <strong class="w2d">Tile Layer</strong> | A repeating pattern or individually painted cells | <a href="{{ '/rendering-and-visuals/tiled-textures-repetition-clipping-and-unlimited-axes/' | relative_url }}#repeat-and-clip-a-texture">3.5 · Tiled Textures &amp; Clipping</a> · <a href="{{ '/tiles-and-terrain/tile-palettes-brushes-and-per-brush-overrides/' | relative_url }}#paint-and-erase-cells">6.3 · Paint a Manual layer in a Prefab</a> |
| <strong class="w2d">Image Region</strong> · Image Occlusion Region | A clickable part of a picture or a part that can cover other artwork | <a href="{{ '/interaction-and-picking/selection-regions-and-hit-testing/' | relative_url }}#paint-a-clickable-image-region">7.2 · Paint a clickable image region</a> · <a href="{{ '/rendering-and-visuals/layers-sorting-and-draw-order/' | relative_url }}#local-occlusion">3.4 · Local occlusion</a> |
| Point · Route | One destination or an ordered path | <a href="{{ '/navigation-and-route-following/authoring-points-routes-and-patrol-paths/' | relative_url }}#author-points-and-bind-a-route">10.2 · Author points and bind a route</a> |
| <strong class="w2d">Shaped Area</strong> · <strong class="w2d">Painted Area</strong> | Queryable geometry, triggers and navigation coverage | <a href="{{ '/interaction-and-picking/shaped-areas-geometry-anchors-bounds-and-infinite-rectangles/' | relative_url }}#define-a-geometric-area">7.3 · Define a geometric area</a> · <a href="{{ '/interaction-and-picking/shaped-areas-geometry-anchors-bounds-and-infinite-rectangles/' | relative_url }}#paint-an-irregular-area">7.3 · Paint an irregular area</a> |
| Light | A local light placed in the scene | <a href="{{ '/lighting/local-lights-color-intensity-radius-and-falloff/' | relative_url }}#choose-a-light-shape-and-falloff">9.2 · Choose a light shape and falloff</a> |
| Generator | Generated placements driven by its settings | <a href="{{ '/prefabs/choosing-a-prefab-object-type/' | relative_url }}#new-object-menu">2.3 · New Object menu</a> |
| Spine object | A skeletal visual supplied by World2DSpine | <a href="{{ '/animation/spine/' | relative_url }}#preview-a-skin-and-initial-clip">8.4 · Preview a skin and initial clip</a> |
