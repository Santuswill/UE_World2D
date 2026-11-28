---
title: "Project Tour, Level Selection & Shared HUD"
chapter: 13
order: 1
section: "13.1"
permalink: /example-project/project-tour-level-selection-and-shared-hud/
---

Open <code class="name">Content/FrontEnd/L_FrontEnd_LevelSelect</code>. The front-end controller owns the menu. Open <code class="name">WBP_FrontEnd_LevelSelect</code> to see the level choices and <code class="name">WBP_FrontEnd_LevelTooltip</code> to see the description a button shows on hover. Follow the selected level reference to the map it opens.

The shared HUD is <code class="name">Content/Shared/WBP_LevelHUD</code>. Look there for the common instructions and Retry/Levels controls. Look in the selected level’s controller for its task text and starting <strong class="w2d">Prefab</strong>. That division lets a new level supply its own goal while keeping navigation familiar.

<p class="illustration" id="fig-13.1-01" lang="zh-CN"><code class="figure-id">FIG-13.1-01</code> （建议配图：选关界面的关卡按钮和悬浮简介，保留底图与关卡名。）</p>
