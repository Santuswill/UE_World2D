# World2D for Unreal Engine

World2D gives Unreal Engine a dedicated 2D rendering pipeline. It draws sprites, tiles, and animated characters directly in the game viewport, with control over layers, draw order, lighting, and occlusion.

The **Prefab Editor** is where you build a scene. Place artwork, Actors, and interactive regions together, then use **Blueprint** to animate characters, move them through the scene, and give them routes and senses. These systems share the same 2D world and work with Unreal Actors and components across side-scrolling action games, top-down adventures, roguelikes, and strategy games.

[Full documentation](https://santuswill.github.io/UE_World2D/) · [Getting Started](https://santuswill.github.io/UE_World2D/getting-started/)

## Key Features

### Dedicated 2D Rendering

- [**UI Materials**](https://santuswill.github.io/UE_World2D/rendering-and-visuals/the-world2d-component-and-its-visual-sources/#draw-an-image-with-a-ui-material) — Draw an Image with a UI material and animate its parameters from Blueprint.
- [**Line Component**](https://santuswill.github.io/UE_World2D/rendering-and-visuals/drawing-paths-with-the-line-component/) — Draw paths through local points with a solid color or a repeating material.
- [**2D Rendering Pipeline**](https://santuswill.github.io/UE_World2D/rendering-and-visuals/) — Draw sprites, tiles, and animated characters directly in the game viewport.
- [**Draw Order & Occlusion**](https://santuswill.github.io/UE_World2D/rendering-and-visuals/layers-sorting-and-draw-order/) — Control visibility with layers, sorting rules, and painted occlusion regions.
- [**Cameras & Minimaps**](https://santuswill.github.io/UE_World2D/cameras-and-map-views/) — Frame the action and show the same world in a live minimap.
- [**Scrolling Backgrounds**](https://santuswill.github.io/UE_World2D/rendering-and-visuals/building-a-multi-layer-parallax-background/) — Build seamless parallax layers with repeating textures.
- [**2D Lighting**](https://santuswill.github.io/UE_World2D/lighting/) — Light scenes with ambient light, local lights, shadows, and emissive artwork.

### Integrated 2D Development

- [**Prefab Editor**](https://santuswill.github.io/UE_World2D/prefabs/) — Compose reusable levels from artwork, Actors, and interactive regions.
- [**Collision & Movement**](https://santuswill.github.io/UE_World2D/collision-and-movement/) — Build top-down movement, side-view jumps, and one-way platforms.
- [**Tiles & Terrain**](https://santuswill.github.io/UE_World2D/tiles-and-terrain/) — Paint maps with terrain rules, weighted variations, and per-tile collision.
- [**Animation**](https://santuswill.github.io/UE_World2D/animation/sprite-and-sequence/) — Drive directional sprites, blends, state machines, and one-shot actions from Blueprints.
- [**Spine Support**](https://santuswill.github.io/UE_World2D/animation/spine/) — Blend skeletal animations, layer actions, and attach equipment with World2DSpine.
- [**Navigation**](https://santuswill.github.io/UE_World2D/navigation-and-route-following/) & [**Perception**](https://santuswill.github.io/UE_World2D/ai-perception/) — Give characters patrol routes, roaming areas, sight, and hearing.
- [**Checkpoints**](https://santuswill.github.io/UE_World2D/prefabs/saving-instance-state-and-building-checkpoints/) — Save and restore Prefab instance state, including collected items and defeated enemies.

## Explore the Examples

[Platformer](https://santuswill.github.io/UE_World2D/example-project/platformer-tile-collision-gravity-flight-and-checkpoints/) · [Roguelike](https://santuswill.github.io/UE_World2D/example-project/roguelike-waves-pickups-upgrades-and-minimap/) · [Detective Story](https://santuswill.github.io/UE_World2D/example-project/detective-story-image-regions-evidence-data-and-cursor-lighting/) · [Spine](https://santuswill.github.io/UE_World2D/example-project/spine-demo-locomotion-layered-aiming-weapons-and-enemy-senses/)

Find a Blueprint call in the [node index](https://santuswill.github.io/UE_World2D/reference/blueprint-node-index/) or a notification in the [event index](https://santuswill.github.io/UE_World2D/reference/blueprint-node-index/#find-a-blueprint-event). For skeletal animation, check [Spine exports and runtime availability](https://santuswill.github.io/UE_World2D/animation/spine/#import-a-matching-skeleton-and-atlas).

## Installation and Project Setup

These steps are for Unreal Engine 5.8.

### Install World2D

> [!IMPORTANT]
> If you are installing the source ZIP, install the Unreal C++ toolchain before opening the project. Unreal uses it to compile the plugin.

1. Close the editor. Open the folder that contains your `.uproject` file.
2. Copy the `World2D` folder into `Plugins`. If your project has no `Plugins` folder, create one. The file should now be at `YourProject/Plugins/World2D/World2D.uplugin`.
3. Double-click the `.uproject` file. If Unreal asks to rebuild the plugin, click **Yes**.
4. In **Edit → Plugins**, check that **World2D** is enabled. Restart if prompted.

> [!TIP]
> Right-click an empty spot in the **Content Browser**. If **World2D** appears in the asset menu, the editor has loaded the plugin.

![The Content Browser menu with World2D selected and asset types such as World2D Prefab and World2D Sequence listed on the right.](docs/assets/images/getting-started/fig-1.1-01.png)

### Which plugins does World2D use?

World2D automatically enables Toolset Registry and Data Validation for editor targets only. Both ship with Unreal Engine.

- **Toolset Registry** exposes World2D’s Prefab tools through MCP.
- **Data Validation** checks World2D assets for setup errors.

**Instanced Struct** (`FInstancedStruct`) lets each Prefab object store its own kind of **Data**. For example, a pickup can store an item name and a quantity. UE 5.8 includes the type and its editor picker, so you can leave the legacy **Struct Utils** plugin off.

### Find the project settings

Open **Edit** → **Project Settings**, then select **Plugins** → **World2D**. The defaults work for your first scene.

- **Layers** — Choose what draws in front and how each layer scrolls as the camera moves. Expand **Layer Groups** and open `Default`. The first scene uses two layers in this group: `Background` and `World`.
- **Lighting** — Set the default lighting for a scene and the maximum lighting resolution for games and previews.
- **Highlight** — Choose the outline styles objects can use when highlighted.
- **Collision** — Set the grid cell size World2D uses to find nearby collision shapes.
- **Picking** — Set the grid cell size World2D uses to find selectable objects under the pointer.
- **Map View** — Set up map presets and the grid used to find objects in a map view.
- **Instances** — Choose when managed objects load or unload and how much of that work can happen per frame.
- **Tile Editor** — Change the spacing, color, and thickness of the tile editor’s grid lines.
- **Fallback** — Choose the axis World2D sorts objects along when their layer name has no sorting rule.

![Unreal Engine Project Settings with World2D selected and the Default layer group expanded to show its layers, including Background and World.](docs/assets/images/getting-started/fig-1.1-02.png)
