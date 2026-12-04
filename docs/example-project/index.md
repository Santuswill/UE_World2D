---
title: "Example Project"
chapter: 13
order: 0
permalink: /example-project/
---

The four demos in this chapter are distributed as a separate Unreal Engine project. [Download the editable example project](https://drive.google.com/file/d/1gmHnyA4FoHrw0Kp7Idx5vbLlEB-LaM0h/view?usp=sharing) to explore the maps and Blueprints, or [download the playable Windows demo](https://drive.google.com/file/d/1IsBHePgJe5rovmdvX885FTPa9wwCqjdE/view?usp=sharing) to try the levels without the editor.

<h2 id="set-up-the-example-project">Set up the editable example project</h2>

The project archive includes **World2DSpine**. Download the **World2D** plugin separately before opening the project.

1. Extract the example project and find the folder containing `World2DDemo.uproject`.
2. Copy the entire `World2D` plugin folder into the existing `Plugins` folder next to `World2DDemo.uproject`, alongside `World2DSpine`. Check that the plugin descriptor is at `Plugins/World2D/World2D.uplugin`.
3. Open `World2DDemo.uproject`. In the Content Browser, open <code class="name">/Game/StartMenu/L_StartMenu_LevelSelect</code> and press **Play** to choose a level.

In this chapter, <code class="name">/Game/</code> is the <code class="name">Content</code> folder beside <code class="name">World2DDemo.uproject</code>. In the Content Browser, select the project’s **Content** folder to follow these paths.

<figure class="guide-figure guide-figure--screenshot" id="fig-13.1-01">
  <a href="{{ '/assets/images/example-project/level-select.png' | relative_url }}" style="width: 100%;"><img src="{{ '/assets/images/example-project/level-select.png' | relative_url }}" width="1920" height="1080" style="width: 100%; height: auto;" alt="The World2D level selection menu lists the four playable demos."></a>
</figure>

<span id="feature-index"></span>

## Level guides

| Section | Jump to a task |
| --- | --- |
| [13.1 · Platformer]({{ '/example-project/platformer-tile-collision-gravity-flight-and-checkpoints/' | relative_url }}) | [Inspect platforms, flight and checkpoints]({{ '/example-project/platformer-tile-collision-gravity-flight-and-checkpoints/' | relative_url }}#inspect-platforms-flight-and-checkpoints) |
| [13.2 · Roguelike]({{ '/example-project/roguelike-waves-pickups-upgrades-and-minimap/' | relative_url }}) | [Inspect waves, upgrades and minimap]({{ '/example-project/roguelike-waves-pickups-upgrades-and-minimap/' | relative_url }}#inspect-waves-upgrades-and-minimap) |
| [13.3 · Detective Story]({{ '/example-project/detective-story-image-regions-evidence-data-and-cursor-lighting/' | relative_url }}) | [Inspect evidence and cursor lighting]({{ '/example-project/detective-story-image-regions-evidence-data-and-cursor-lighting/' | relative_url }}#inspect-evidence-and-cursor-lighting) |
| [13.4 · Spine Demo]({{ '/example-project/spine-demo-locomotion-layered-aiming-weapons-and-enemy-senses/' | relative_url }}) | [Inspect the player and enemy Blueprints]({{ '/example-project/spine-demo-locomotion-layered-aiming-weapons-and-enemy-senses/' | relative_url }}#inspect-the-player-and-enemy-blueprints) |

<h2 id="find-the-level-menu-and-shared-hud">Find the level menu and shared HUD</h2>

Open <code class="name">/Game/StartMenu/L_StartMenu_LevelSelect</code>, the project’s startup map. <code class="name">/Game/StartMenu/BP_StartMenu_Controller</code> creates the selection menu. Open <code class="name">/Game/StartMenu/WBP_StartMenu_LevelSelect</code> to find the four playable map references. For the hover description, follow <code class="name">/Game/StartMenu/WBP_LevelButton</code> to <code class="name">/Game/StartMenu/WBP_StartMenu_LevelTooltip</code>.

The shared HUD is <code class="name">/Game/Shared/WBP_LevelHUD</code>. Look there for the common instructions and Retry/Levels controls. Look in the selected level’s controller for its task text and starting <strong class="w2d">Prefab</strong>. That division lets a new level supply its own goal while keeping navigation familiar.

<h2 id="find-a-feature-in-the-demo">Find a feature in the demo</h2>

| To see this feature in use | Open in the demo | Read next |
| --- | --- | --- |
| Saved objects and a respawn point | <code class="name">/Game/Levels/Platformer/Objects/BP_Plat_Checkpoint</code> | <a href="{{ '/prefabs/saving-instance-state-and-building-checkpoints/' | relative_url }}">2.7 · Instance State &amp; Checkpoints</a> |
| A Route driving a patrol | <code class="name">/Game/Levels/Platformer/Objects/BP_Plat_Patroller</code> | <a href="{{ '/navigation-and-route-following/authoring-points-routes-and-patrol-paths/' | relative_url }}#choose-route-traversal">10.2 · Choose route traversal</a> |
| A collectible with overlap | <code class="name">/Game/Levels/Roguelike/BP_Rogue_Heart</code> | <a href="{{ '/collision-and-movement/overlap-events-blocking-hits-and-swept-movement/' | relative_url }}#configure-a-pickup-trigger-or-projectile">5.2 · Configure a pickup, trigger or projectile</a> |
| A map larger than the gameplay view | <code class="name">/Game/Levels/Roguelike/UI/WBP_Rogue_Minimap</code> | <a href="{{ '/cameras-and-map-views/adding-a-map-view-to-a-widget/' | relative_url }}#center-the-minimap-on-the-player">4.5 · Center the minimap on the player</a> |
| Evidence stored on interactive artwork | <code class="name">/Game/Levels/Story/PF_Story_Control</code> | <a href="{{ '/interaction-and-picking/interaction-names-structured-data-and-instance-references/' | relative_url }}#populate-an-evidence-panel">7.4 · Populate an evidence panel</a> |
| A cursor light on a room image | <code class="name">/Game/Levels/Story/BP_Story_Controller</code><br><code class="name">/Game/Levels/Story/BP_Story_View</code> | <a href="{{ '/lighting/local-lights-color-intensity-radius-and-falloff/' | relative_url }}#move-a-light-with-the-cursor">9.2 · Move a light with the cursor</a> |
| Locomotion under a firing animation | <code class="name">/Game/Levels/Spine/ABP_Spine_Player</code> | <a href="{{ '/animation/spine/locomotion-with-blend-1d-forward-and-backward-movement/' | relative_url }}#layer-aiming-and-firing">8.5 · Layer aiming and firing</a> |
| A swept projectile hit | <code class="name">/Game/Levels/Spine/BP_Spine_GunBullet</code> | <a href="{{ '/collision-and-movement/overlap-events-blocking-hits-and-swept-movement/' | relative_url }}#bind-contact-events">5.2 · Bind contact events</a> |
