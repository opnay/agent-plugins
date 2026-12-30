---
name: plan
description: Manage a work plan in the primary conversation with the Pipe-flow CLI. Use for tasks that need planning, temporary workflows, or tracking an existing Pipe-flow run. Skip direct answers and ACP workers.
---

# Plan with Pipe-flow

Use one Pipe-flow plan for the authorized task. Answer direct questions without creating a plan. In an assigned ACP workflow or when PIPE_FLOW_WORKER is set, follow the assigned pipes and handoff protocol. Do not call the planner.

1. Run `pipe-flow context`. Match the selected project location and canvas to the intended target. A system canvas is for requests without a project. If the target differs, report the mismatch and hold execution. If the CLI or server is unavailable, report the blocker. Do not silently switch projects or substitute a different planner.
2. Send JSON on stdin to `pipe-flow plan`. Use the exact canvas ID and numeric version from context. Preserve the user's scope and exclusions in the request. Give each workflow a unique name, concrete outcome and handoff. Put relevant saved pipe IDs inside each workflow. Use an empty array when none apply. Global pipes apply automatically. The executing agent creates instant pipes.

```json
{
  "canvasId": "<canvasId>",
  "canvasVersion": 1,
  "request": "<authorized scope>",
  "workflows": [
    {"name": "Implement", "description": "Make the requested change and identify affected behavior.", "pipes": ["<pipeId>"]},
    {"name": "Verify", "description": "Check the acceptance criteria and report evidence.", "pipes": []}
  ]
}
```

3. Keep the returned ID. For a plan-only request, report the plan and ID and stop. Planning grants no execution permission. Use existing authorization for the exact scope. Honor any explicit approval gate.
4. Start authorized work once with `pipe-flow run <id>`. Check `pipe-flow status <id>` before resuming or after an uncertain response. Never repeat a start blindly or perform the delegated work in parallel. For a stale plan, recheck context and scope before replanning.
5. Monitor running work with status. For a waiting session, inspect the last result and identify what the same session needs in the web UI. Report failed or stopped work accurately. On completion, check the results against the request. Include the actual worktree path when relevant. Do not assume merge, push or PR creation.
