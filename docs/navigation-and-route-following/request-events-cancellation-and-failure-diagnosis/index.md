---
title: "Move Results & Cancellation"
chapter: 10
order: 4
section: "10.4"
permalink: /navigation-and-route-following/request-events-cancellation-and-failure-diagnosis/
---

A move can finish, fail or be replaced by a new request. Read its result on the agent before deciding what to start next.

<h2 id="handle-cancellation-and-failure">Handle cancellation and failure</h2>

Keep the move request or its ID in the agent Blueprint. When the guard switches from patrol to chase, call <strong class="w2d">Cancel Move</strong> or handle the cancellation caused by the chase request replacing the patrol. Check the ID in completion handlers so an old result cannot start a second patrol.

| Move result | How to handle it |
| --- | --- |
| Success | Continue to the next goal or behavior. |
| Cancelled | Did gameplay cancel the move, issue another request or switch to manual control? |
| Invalid Request | Check the agent, target and request settings. |
| No Path | Inspect the start, goal and available clearance between obstacles. |
| Blocked | Compare the collision body and supporting floor with the intended path. |
| Target Lost | Is the tracked destination Actor still valid? |
| Budget Exceeded | Inspect the searched area and planner allowance. |

Use <strong class="w2d">Draw Current Path</strong> to compare the planned route with actual motion.

<p class="illustration" id="fig-6.8-01" lang="zh-CN"><code class="figure-id">FIG-6.8-01</code> （建议配图：展示异步移动节点的完成与失败输出，并标出可以读到的 Result。）</p>
