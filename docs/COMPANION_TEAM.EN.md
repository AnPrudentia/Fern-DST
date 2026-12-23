# Multiple companions 0.7.0

[Original Chinese](COMPANION_TEAM.md) · Historical version notes.

Each player may bind up to two named vanilla Wilsons. The server roster supplies real names, stable slot IDs, entity GUIDs and binding state; clients do not guess names from model responses. Names are companion aliases, not changes to character prefab.

## Pausing and resuming

When gameplay pauses, companions retain bindings and task boards, and frontend continues sending paused heartbeats. Game actions, search budgets and task waits freeze according to simulation time. On resuming, refresh companion observation first; started actions continue and unconfirmed dispatches are chosen again using new state.

## Usage

Update server and client mods, re-enter world and restart local Python:

```powershell
python python/mcp_agent/companion_agent.py --execute
```

Click Companion on the right-hand HUD to open panel, summon, choose targets, switch command/autonomous mode and toggle chat listening. Roster shows each companion's current activity. Or use in-game chat:

```text
/buddy summon 一号
/buddy summon 二号
/buddy list
/buddy ai
@一号 收集三根草，然后回来
@二号 收集两根树枝，然后回来
@一号 @二号 帮我收集建科学机器的材料
@全体 停止
```

The sample summons One and Two, lists roster, enables listening, directs One to gather three grass and return, Two to gather two twigs and return, both to gather Science Machine materials, and everyone to stop.

Without ordinary chat, use `/buddy do @一号 ...`. Unaddressed requests go to unified planner for distribution across all bound companions. Unaddressed stop/follow/stay/release apply to all bound companions. `/buddy stop @一号` stops only One. Panel Stop and Stay and `/buddy stop` execute immediately, invalidating that companion's unaccepted plans. Chat `@一号 停止` (One stop) is interpreted by model.

Set names at first summon, 1–12 characters, no whitespace or @; `全体` / `all` / `自己` reserved. @ must be at the start, names space-separated; supports consecutive multiple mentions. Unknown names or missing body reject entire message. Repeating same-name summon recovers same companion. Omit name to prefer first; use a different name to create second. Release preserves roster reservation in current server session, not for renaming or infinite spawning.

## Companion autonomous mode

| Controlled object | Command | Autonomous |
|---|---|---|
| Player character | With chat listening, enter `@自己 需求` (self request) | Edit goal and start autonomy in Character Control panel |
| Companion | `/buddy do 需求` (request) | `/buddy auto 长期目标` (long-term goal) |

After summon, enter `/buddy auto 维持营地箱子里的草和树枝储备` (maintain camp chest stock of grass and twigs). Bound companions share this goal, and unified planner allocates milestone tasks by their respective state. One companion is sufficient. After milestone completion plan the next batch. If temporarily blocked or goal currently satisfied, check again after 30 seconds.

`/buddy do @一号 给我三根草` (One, give me three grass) temporarily takes over One. After completion, One resumes long-term goal according to latest state. Switching panel to Command or `/buddy auto off` stops team autonomous work. Accepted temporary commands continue; afterward companion resumes following. Switch back to Autonomous or type `/buddy auto` to resume session's last goal.

## Planning and execution

Server isolates roster by actual RPC player. Each slot reuses server executor while individually maintaining binding token, instruction revision, action ID, heartbeat and transfer receipts. One client HTTP exchange uploads whole-team state, with characters' states independent.

Current mod sends unified team snapshots, even for one companion. If team snapshot errors occur, update DST Buddy Agent and re-enter.

Only one actual DeepSeek planner runs locally. Characters needing planning submit local request tickets. Unified planner sees all member states, current boards, and recent addressed messages; it may modify only boards requested this round. Model `assignments` are grouped by buddy ID. Task type and parameters directly share an object, e.g. `{"type":"collect","prefab":"cutgrass","count":4}` or `{"type":"return_owner","at":"night"}`. Collect quantity is backpack target total; new `at:"night"` means next nightfall. Program fills ordinary fields, converts to internal `team_plan` and each character's `task_board/agent_reply`. Reuse task IDs for existing tasks; cancel via `cancel_task_ids`. Validate characters, capabilities and tasks for the whole batch before checking timeliness against control and dialogue revisions captured at request start. Then distribute to original `CompanionAgent`. Maximum six tasks and two focus tasks each; common planning request and scheduling layers apply. Dependencies may reference only own tasks.

Actions can run in parallel. A chat message to One triggers background replanning while both companions continue their boards. Pure dialogue replies directly; new board accepted using latest state after current action settles. Only the latest dialogue revision's result can be accepted for successive messages. Other still-valid requests enter next batch. One model request at a time. In team command mode, a finished character rejoins while others keep working. Team completion requires all active characters complete. If only this round's requested character finishes while others work, team remains working while accepting that character's completion reply. Replies distribute alongside each member's board via native speech.

Existing `.env`, local transport setup and port 8766 remain; no separate Python instance per companion. Each player uses their own key; server does not call model. Two companions' states and assignments increase context usage rather than maintain two independent model conversations.

## Scheduled rendezvous

"Return at dark" and "return before dark" both use `return_owner` task `at: {day: 1, phase: "night"}`. `at` can use day's `progress` instead of `phase`.

Server observation includes next actual phase, game seconds until transition, and current day/dusk/night duration. Executor estimates departure using distance to owner, companion running speed and detour allowance. Once return begins, entering four units of owner completes, early arrival permitted. Companions already near owner when accepting retain return task and complete if still nearby at target time. Predicted lateness and missed deadline notify DeepSeek separately in background; original target time persists.

## Enemy evacuation

When a nearby enemy targets a companion in combat, server interrupts current action and selects a land destination away from threat. Board actions pause during evacuation and resume after lock-on ends. Server logs evacuation start, no safe destination, end and death cause.

## Each companion speaks for itself

Unified planner is solely internal assignment manager, not a chat character. Each companion provides a short first-person Chinese utterance in `assignments[buddy_id].reply`. For shared tasks, each explains its own arrangement; reply to `@一号` goes only to One. Completion, blockage and supply requests are also reported by each corresponding companion without extra team summary.

Python calls `buddy_reply` through existing task layer; corresponding server entity speaks and owner's chat shows its true roster name. Client deduplicates by buddy and message ID. Old `team:true` announcements are ignored rather than impersonate a companion. Mod status, format errors and connection exceptions remain system messages. Each player still has one real model planner; character speech adds no calls.

0.6.3 initializes identical network name fields on both sides of each Wilson; only summoned/rebound companions get roster alias. Client's in-game display name updates from network field. Human Wilson's field stays empty, original name retained. Overhead replies use native networked talker broadcast, up to 60 characters per page, shown for 3–8 seconds based on reading length before changing. No added talking animation, and new reply, instruction change or binding loss cancels old pending pages. Bubbles only visible when character normally visible, but owner chat is accessible outside view. Update requires server and clients re-enter world.

## Sharing and conflicts

Share actually observed building positions with provenance. Each companion's building memory cap remains 64. Local reobservation updates facts; do not copy other inventories or unlock technology. The companion must approach a Science Machine to refresh its own technology.

Gathering/chopping/mining temporarily reserve resource entity GUID locally. Other companions filter that entity and wait if reserved; release on action end, instruction change or expiration. Chests retain native capacity/occupancy checks and temporary waits. Not a global world lock or guarantee against competing teams of other players.

This release supports giving, dropping, waiting for supplies between companions and owner, and chest inspection/deposit/withdrawal. Companions save with server shard world; after reopening wait in place until owner takes control. Direct companion-to-companion transfers, cross-character dependencies and cross-cave migration are not implemented at this stage. Autonomous planning uses current supported actions, suitable for gathering, storage and crafting supply tasks.

## Verification entry points

Summon two companions, check names/map icons, separately assign grass and twigs, verify simultaneous action. Give only One a new request and check Two continues; then `@全体 停止`. Finally send an unaddressed joint request and observe assignment and individual completion replies.

Python `logs/companion_agent.jsonl` includes `team_plan_requested/team_plan_adopted` and each character's `buddy_id`. MCP `buddy_observe()` returns team; `buddy_observe(buddy_id)` returns one. With two members, other character tools require `buddy_id`. Character speech uses `buddy_reply(..., buddy_id)`; completion ends only that character's contribution.

0.6.0 initial live test verified assignment, parallel work and individual completion: one delivered berries and made a torch, other crafted axe and obtained/delivered logs. This test did not cover individual @ interruption. 0.6.1 fixes last-chop misjudgment after tree component replacement, using fresh observation after receipt. Plan repair preserves team response format and errors identify exact character and field. Model availability and correct output still require live tests.

0.6.4 completion keeps historical progress for same ID and target; storing collected items does not revive old gathering/return tasks. Board validation uses executor's existing completion view, not an empty executor reconstructing past inventory. Unchanged completed deposits do not require currently visible chest; new ID, higher quantity, different chest or incomplete operations require current observation. Real repeated requirements use new ID or change target. Repeated disconnections while paused logged at most once each 30 seconds; on recovery `cycle_error_end` records duration, repetition and suppressed count. Other execution failures log immediately.

## External MCP board

In DSH, configure repository `python/mcp_server/companion_server.py` as stdio service startup script. Once mod connects via local bridge and binds companion, assign work through MCP. Service expands flat tasks, validates and executes in background.

- `submit_task(task, buddy_id)`: add task.
- `submit_task_board(board)`: bulk merge; dual companions use `board.assignments` grouped by buddy ID.
- `get_task_board(buddy_id)`: inspect progress and active actions.
- `update_task(task_id, changes, buddy_id)`: modify task.
- `delete_task(task_id, buddy_id)`: delete task and stop active action it drives.

Omit `buddy_id` with only one bound companion. DSH and built-in agent start the same MCP service. Built-in agent calls DeepSeek in its own process. Both can read state and revisions via `get_planning_state`, submit plans via `submit_task_board` versions parameter, and return in-game replies via `send_planning_reply`.
