---
title: "Level Selection, Shared HUD & Feature Index"
chapter: 13
order: 1
section: "13.1"
permalink: /example-project/project-tour-level-selection-and-shared-hud/
---

The front-end assets select the map, the shared HUD supplies common controls, and each level controller supplies the level-specific goal.

<h2 id="find-the-level-menu-and-shared-hud">Find the level menu and shared HUD</h2>

Open <code class="name">Content/FrontEnd/L_FrontEnd_LevelSelect</code>. The front-end controller owns the menu. Open <code class="name">WBP_FrontEnd_LevelSelect</code> to see the level choices and <code class="name">WBP_FrontEnd_LevelTooltip</code> to see the description a button shows on hover. Follow the selected level reference to the map it opens.

The shared HUD is <code class="name">Content/Shared/WBP_LevelHUD</code>. Look there for the common instructions and Retry/Levels controls. Look in the selected level’s controller for its task text and starting <strong class="w2d">Prefab</strong>. That division lets a new level supply its own goal while keeping navigation familiar.

<p class="illustration" id="fig-13.1-01" lang="zh-CN"><code class="figure-id">FIG-13.1-01</code> （建议配图：选关界面的关卡按钮和悬浮简介，保留底图与关卡名。）</p>

<h2 id="find-a-feature-in-the-demo">Find a feature in the demo</h2>

| To see this feature in use | Open in the demo | Read next |
| --- | --- | --- |
| Saved objects and a respawn point | Platformer → BP_Plat_Checkpoint | <a href="{{ '/prefabs/saving-instance-state-and-building-checkpoints/' | relative_url }}">2.7 · Instance State &amp; Checkpoints</a> |
| A Route driving a patrol | Platformer → BP_Plat_Patroller | <a href="{{ '/navigation-and-route-following/authoring-points-routes-and-patrol-paths/' | relative_url }}#choose-route-traversal">10.2 · Choose route traversal</a> |
| A collectible with overlap | Roguelike → BP_Rogue_Heart | <a href="{{ '/collision-and-movement/overlap-events-blocking-hits-and-swept-movement/' | relative_url }}#configure-a-pickup-trigger-or-projectile">5.2 · Configure a pickup, trigger or projectile</a> |
| A map larger than the gameplay view | Roguelike → WBP_Rogue_Minimap | <a href="{{ '/cameras-and-map-views/adding-a-map-view-to-a-widget/' | relative_url }}#center-the-minimap-on-the-player">4.5 · Center the minimap on the player</a> |
| Evidence stored on interactive artwork | Story → PF_Story_Control | <a href="{{ '/interaction-and-picking/interaction-names-structured-data-and-instance-references/' | relative_url }}#populate-an-evidence-panel">7.4 · Populate an evidence panel</a> |
| A cursor light on a room image | Story → BP_Story_Controller and BP_Story_View | <a href="{{ '/lighting/local-lights-color-intensity-radius-and-falloff/' | relative_url }}#move-a-light-with-the-cursor">9.2 · Move a light with the cursor</a> |
| Locomotion under a firing animation | Spine → ABP_Spine_Player | <a href="{{ '/animation/spine/locomotion-with-blend-1d-forward-and-backward-movement/' | relative_url }}#layer-aiming-and-firing">8.5 · Layer aiming and firing</a> |
| A swept projectile hit | Spine → BP_Spine_GunBullet | <a href="{{ '/collision-and-movement/overlap-events-blocking-hits-and-swept-movement/' | relative_url }}#bind-contact-events">5.2 · Bind contact events</a> |
