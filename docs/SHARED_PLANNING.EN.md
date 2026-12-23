# Shared planning and task layer

[Original Chinese](SHARED_PLANNING.md) · Historical client/companion architecture; see current unified server-side mainline README for current entry points.

Client agent and server companion share planning rules and priority task boards. At the version described, separate entry points were `python/mcp_agent/mcp_agent.py` and `python/mcp_agent/companion_agent.py`; each player uses their own model.

| Layer | Shared implementation | Separate adapters |
|---|---|---|
| Planning | `planning_core.py`: base prompt contract, complete-turn history trimming, DSTKnowledge, default model and output budget | Current state, capability limits, query tools |
| Request | Common `request_json_plan`: tool queries, response validation, one repair retry, stale cancellation, usage logs | Old client retained recipes/places/map queries; companions support server recipes, observed buildings and local chests; whole map not migrated |
| Reply | Common `validate_reply`: reply/completed/blocked; completion requires evidence and no unfinished tasks | Client stops on completion, companion follows |
| Tasks | `python/common/task_board.py` and `priority_board.py`: target format, validation, dependencies, priority, focus, scheduled start, completion history, merge | Each provides target validation and progress calculation |
| Execution | Shared task layer selects executable tasks | Native client actions/navigation; companion server RPC |

Companions use the same `PriorityBoardExecutor` through `companion_tasks.py`, no independent sequential task scheduler. Each end still maintains its own asynchronous main loop, query tools and native action selection.

## Multiple companions and shared main loop

Historically split `companion_team_planner.py` / `companion_team_bridge.py` / `companion_team_agent.py` and `jev_companion_team_*.lua` were merged into `companion_planner.py`, `companion_bridge.py`, `companion_agent.py`, `jev_companion_client.lua` / `jev_companion_server.lua`. Player and companion now share `PlanningClient` in `planning_client.py`, `run_planning_loop()`, `AgentMemoryStore`, `ContextHarness` and `ExternalAgentBackend`.

Only one real `CompanionPlanner` locally. Character requests enter unified queue first, one model response contains original-format board for each companion needing planning, distributed after entire batch validation. Each companion still uses `CompanionTasks`, `PriorityBoardExecutor` and native executor. Model calls serial, actions parallel; a waiting character does not freeze another.

Team response submits simplified tasks by buddy ID, adapted to internal `team_plan`; each character retains `task_board` or `agent_reply`. Max six tasks and two focus each, dependencies limited to own board; team shares building facts only, inventory and technology isolated by character. Both ends support asynchronous planning through `dialogue_revision`. See [multiple companions](COMPANION_TEAM.EN.md) and [memory and external callbacks](AGENT_MEMORY_AND_BACKENDS.EN.md).

Requests reuse `request_json_plan` and common knowledge. Context upgraded to `world_id`-isolated append-only + threshold-triggered compression harness (default 128K, compress at 75%, retain latest four rounds). Initial reasoning medium, repair none. Original single-character output budget 4096 remains; team response budget 8192.

0.6.2 team's outer response no longer emits player-visible replies. Each `LOCAL_PLAN.reply` is the matching companion's first-person speech through original `buddy_reply` and native entity. Shared work each describes own assignment; replanning for one character does not cause untargeted characters to repeat. Common task format and single-character executor remain reused.

## Companion goal format

```json
{
  "kind": "task_board",
  "goal": "采三根草后返回主人",
  "reply": "我采三根草，再回来。",
  "tasks": [
    {"id": "grass", "title": "Collect grass", "priority": 2, "focus": true,
     "target": {"type": "inventory", "prefab": "cutgrass", "count": 3}},
    {"id": "back", "title": "Return to owner", "priority": 2,
     "depends_on": ["grass"], "target": {"type": "return_owner"}}
  ]
}
```

The sample goal means "gather three grass then return to owner"; reply "I'll gather three grass, then come back." Collection quantity is total backpack target. `depends_on` expresses order; priority itself does not imply dependency. Normal tasks may include `start_at`, max two focus tasks. These are directly shared task-layer rules.

Companion adapter now mostly aligned with player side; supports `inventory {prefab,count,recipe_id?,allow_search?}`, `structure {prefab,recipe_id,placement|{x,z,radius?}}`, `equip {prefab}`, `unequip {prefab}`, `eat {prefab,count?}`, `hunger_ratio {at_least}`, `drop_item {prefab,count}`, `give_owner {prefab,count}`, `receive_item {prefab,count}`, `inspect_storage` / `deposit` / `withdraw` (supports `treasurechest` / `dragonflychest` / `icebox`, unified `building_id`, bulk transfers), `visit_building {building_id}`, `set_home` / `return_home` / `stay_home` (including `duration` / `end_at`), `refuel` (count and percentage), `cook_meal`, `ignite_tree`, `move_to {x,z,arrival_radius?}`, `return_owner`, `follow`, `stay`. See [action migration](COMPANION_ACTIONS.EN.md) and [agent memory and external callbacks](AGENT_MEMORY_AND_BACKENDS.EN.md).

Latest server `capabilities` determines plannable abilities. Combat and full-map region-graph navigation were not exposed at the version documented here. Legacy companion prototype format retained only as input conversion compatibility; execution still uses common board.

## Interruption and replanning

New message to same companion cancels stale planning. Refresh completed progress using latest observation, then let DeepSeek revise. Board merge retains unfinished tasks; delete through `cancel_task_ids`. Changing companion or session clears old character board and dialogue history.

After board completes, check full player requirement. With only scheduled or blocked tasks, common idle reason triggers one assessment. Same waiting arrangement doesn't repeatedly call model; execute automatically at start time. When no target nearby, default local search. If disabled or no safe destinations, explain limits and rejoin.

Companion `companion_search.py` maintains local grids and source memory, reusing resource relationships from original explorer. Old client region-graph explorer is separately adapted. Both reuse `PriorityBoardExecutor` search time/distance, 15-second cooldown recovery and new nearby resource cooldown-release rules. Ordinary tasks allow opportunistic gathering for other executable tasks; focus restricts scope. Spatial memory survives budget cooldown. See [perception and search](COMPANION_PERCEPTION.EN.md).

## Future changes

Companion `progress_evaluator` integrates server transfer receipts into same `PriorityBoardExecutor`. `give_owner/drop_item/deposit/withdraw` use cumulative completion rules matching old storage tasks; signature includes chest GUID so switching chests does not inherit count. Duplicate results or same receipt use cumulative maximum only; quantity revisions retain progress. `receive_item` only waits for backpack total after active player giving, not auto-gathering or taking from player backpack. See [transfer contract](COMPANION_STORAGE.EN.md).

Modify `planning_core.py` for model requests, history length, retry and response rules. Modify common board and `PriorityBoardExecutor` for task format and scheduling. New actual capability requires executor and telemetry first, then enable capability validation. Common-layer optimization must run both ends' regression tests.

Common-layer migration itself is Python-only. 0.2.0 action migration also updates Lua, requiring re-entry and local Python restart.

Companion 0.6.4 retains same-ID, same-target historical completion during verification; model validation reuses merge_goals and current executor view rather than creating empty executor to recompute old inventory. Individual results in joint planning can be confirmed first; team working/completed status constrained by valid member outcomes. Old client's batch-switch rules remain unchanged.
