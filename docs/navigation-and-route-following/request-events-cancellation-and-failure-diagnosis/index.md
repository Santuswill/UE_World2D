---
title: "Request Events, Cancellation & Failure Diagnosis"
chapter: 10
order: 8
section: "10.8"
permalink: /navigation-and-route-following/request-events-cancellation-and-failure-diagnosis/
---

Store the request or its ID when you start a move. Cancel Move ends the active task. A new move or manual movement input can replace it too. Handle Cancelled as a normal result when a guard switches from patrol to chase.

Read the result before changing settings. Target Lost means the tracked target is gone. Blocked means movement stopped making progress. No Path calls for checking the start, goal and available passage. Budget Exceeded means the planner exhausted its allowance. Use Draw Current Path to compare the plan with what the body actually does.

<p class="illustration" id="fig-6.8-01" lang="zh-CN"><code class="figure-id">FIG-6.8-01</code> （建议配图：展示异步移动节点的完成与失败输出，并标出可以读到的 Result。）</p>
