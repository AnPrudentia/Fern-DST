# DST Buddy Agent 0.7.0 — historical usage manual

[Original Chinese manual](README.md) · [Current mainline setup (English)](../../README.md)

> This is the English translation of the version 0.7.0 companion manual, not an independently verified description of v0.9.0+ unified player/companion control. Command aliases are preserved. Chinese sample chat messages are explained in English rather than silently changed.

A standalone server-side companion mod. Every player can have two named, vanilla Wilson characters which are created and bound without T-mod. The server manages ownership and executes actions. Each player's client and local Python call their own DeepSeek service; the API key does not enter the mod or get sent to the game server.

## Installation and minimum live test

1. Install this directory as `mods/dst_buddy_agent`, enable **DST Buddy Agent** under the world's server mods and re-enter. Participating clients need the same mod version. When using both mods, update to matching versions. `@自己` (self) goes to player control, `@伙伴名` (companion name) and `@all` go to companions.
2. On safe land while alive, click the Companion button on the right-hand HUD, expand the panel, click Summon Companion and enter a name. Or use chat: `/buddy summon 一号` then `/buddy summon 二号` to create a second. The mod prefers recovering an existing companion or binding an available nearby Wilson. Otherwise it creates one 2–4 units away on safe land; by default it follows when successful. No helper mod or console required. Hold the small button to the right of Companion to drag the entry up/down; release to save its position locally. The panel expands underneath it.
3. `/buddy stay` holds position; `/buddy follow` resumes following; `/buddy stop` interrupts the current arrangement immediately. Repeating `/buddy summon` does not create duplicates. After release or disconnection it prefers recovering your own companions from this session regardless of owner distance, without teleporting. When an existing companion dies, it explains the reason rather than directly spawning a replacement.
4. The panel shows the roster and current behavior. Select everyone or one companion, then Stop and Stay or Follow Me. A single selected companion can be recalled or unbound. Chat commands also support `/buddy list`, `/buddy status`, `/buddy stop @一号`, `/buddy release @二号`. Manual commands without @ apply to all bound companions.

These manual behaviors need neither Python nor an API key. The unified entry is `/buddy summon`: recover your companion, bind an available nearby Wilson, or create one if none exists. `/buddy bind` is a compatibility alias with identical behavior. Creation only occurs when explicitly summoned, not automatically for everyone joining. Real players, other owners' companions and entities managed by another AI are excluded.

Binding creates an owner-only vanilla global map icon displaying the Wilson portrait and the matching companion name. The server continuously tracks the location. A private `maprevealer` shares terrain around the companion's current position with the owner every second. Map discovery progresses with movement and remains afterward. It neither backfills historical paths nor directly reads AI map memory. Tracking and sharing work at a distance, with no group mod, Python, or model call. They stop on unbinding, the owner going offline, or entity deletion; no cross-cave sharing. After updating Lua, re-enter and run `/buddy summon`.

0.2.4 removed owner-distance caps for distant recovery, task execution, and following. Returning to an owner is not interrupted just because total time exceeds 20 seconds as long as movement continues; replan after 20 consecutive seconds without progress. Explicit single moves remain limited to 20 units from the companion, and work targets/build points still use native validity checks. Restart Python to use the new return-progress decision.

0.2.5 prevents companions from entering engine distance-sleep while bound. Following now uses native `GoToEntity` to track a moving owner. If there is no displacement for more than five seconds, clear failed path cache and retry. If waiting on path search, allow 15 seconds before retry. Resume normal sleep after unbinding or owner disconnect. Map location cannot prove the entity is currently active; verify actual following in-game.

`/buddy status` shows following phase, distance to owner and sleep state. Server `[JEV_COMPANION]` `follow_state` events record position, sleep, movement updates, path waiting and re-path counts, immediately on a phase change and at most once every ten seconds during continuing follow. This distinguishes command delivery, actual movement, no path and stopped heartbeat without Python or model calls.

0.3.0 adds [server-side local perception and resource search](../../docs/COMPANION_PERCEPTION.md) (Chinese): server provides nearby terrain, danger and passable short destinations; Python maintains limited spatial memory and chooses search direction. If grass is not nearby, continue searching by default and gather when found. Shared board dependencies, focus and search budget still apply. Search steps do not individually call the model or read whole-map resources. Re-enter and restart Python.

0.4.0 adds [item handoffs and chest lookup/deposit/retrieval](../../docs/COMPANION_STORAGE.md) (Chinese). Players use vanilla give to supply companions. Companions can give to their owner, drop a specified quantity, or wait for player supplies. Ordinary/dragonfly chests are observed by the server near the companion. Approach first, then check validity and capacity before transferring. Actual transfer receipts feed the shared task layer so retries do not double-count. Re-enter and restart Python.

0.4.1 changes temporary `chest_busy` to local waiting, resuming the task after the chest closes. Only occupancy continuing for 60 seconds is escalated to the model, and does not count as action failure. Actual progress resets consecutive failures. Adds `storage_wait/storage_resume` logs, chest opener GUID and whether the opener is the owner. Re-enter and restart Python.

0.4.2 completes `unequip {item_guid}` and board `unequip {prefab}`. Newly crafted tools may auto-equip; when needed for giving, dropping or storing, the task layer unequips first without an extra model call. Check inventory capacity and equipment constraints before unequipping, without automatically dropping when space is insufficient. Equipment telemetry adds `can_unequip/unequip_reason` and prioritizes retaining equipped items. Re-enter and restart Python.

0.5.0 adds [seen-building memory and return](../../docs/COMPANION_PLACES.md) (Chinese). Retain memory after leaving the 20-unit observation radius, return by building ID with native pathfinding, and update technology upon arrival. Ordinary coordinate movement is still limited to 20 units. Re-enter and restart Python; bring the companion near a Science Machine to establish memory first.

0.6.0 adds [multiple companions and unified planning](../../docs/COMPANION_TEAM.md) (Chinese). Names come from the server roster; supports `@名字`, multiple @ mentions and `@全体`. One DeepSeek plan per player distributes multiple local boards, each companion executes independently in parallel, and new messages pause only targeted companions. Requests without @ go to the unified planner for allocation. Share observed building facts while independently evaluating inventory and technology; gathering/work targets are temporarily claimed to avoid contention for the same entity. Re-enter and restart Python.

0.6.1 fixes a false "no progress" result when the last tree chop replaces the stump component. Handle receipts and refresh observation before choosing a new target. Adds text constraints for each companion board's goal, reply and completion evidence, fixes retries preserving the outer team_plan structure, and identifies companion and concrete field in error logs. Re-enter and restart Python.

0.6.2 routes everyday conversations to individual companions. Each board must provide its own first-person reply, spoken by the corresponding entity and shown under its name in chat. Shared work is explained separately by each companion; when one is addressed, others do not repeat announcements. Removes top-level team_plan.reply, team-chat tools and team announcement entry point while keeping system/error messages. Re-enter and restart Python.

0.6.3 synchronizes roster names to in-game display names on summon/rebind; hover over companions to distinguish them. Map and chat use the same alias. Replies use native networked overhead bubbles in pages of up to 60 characters, each shown 3–8 seconds, with no additional speaking animation. A new reply replaces unplayed pages of the old reply. Human names remain unchanged. Requires matching server and client versions and re-entry.

0.6.4 fixes old gathering/return tasks reactivating during completion checks: completed steps with the same ID and target retain their completion records, and spent or delivered inventory does not trigger repeated collection. A truly new work round uses new task IDs or adjusted targets. Completed chest history does not require that chest still be visible; new transfer tasks still check the current chest. A single companion's completion no longer triggers model repair retries simply because another is still working. Repeated disconnect logs caused by pausing are limited to one every 30 seconds and summarized on recovery. Mainly Python fixes, requiring Python restart. 0.6.3 bubbles and names remain.

0.7.0 adds [companion autonomous mode](../../docs/COMPANION_TEAM.md#伙伴自主模式) (Chinese). Use `/buddy auto 长期目标` (long-term goal) to enable. A specified companion resumes the long-term goal after temporary commands finish. `/buddy auto off` switches back to command mode.

## Start AI on your own computer

0.5.1 stores the matching returned building ID arrival receipt so that the same completed return is not resubmitted if later observation briefly falls outside the three-unit boundary. Planning errors include `planning_detail` stage and exact cause, remove actual API keys before recording, and do not log raw requests or full model response bodies. Re-enter and restart Python.

Run these commands in **the repository root** using the project's Python environment and `python/requirements-mcp.txt`.

First configure the local loopback bridge (the installer already did this step for the original development machine):

```powershell
python python/mcp_server/companion_server.py --configure-only --write-mod-config "C:\Program Files (x86)\Steam\steamapps\common\Don't Starve Together\mods\dst_buddy_agent\scripts\jev_companion_config.lua"
```

Local transport token is stored in `logs/companion_bridge.json`; the mod only stores the same local token, not a model API key. Configure separately on each computer and re-enter. Distributed packages disable local HTTP by default; a host's configuration must not be reused for every player.

Configure `DEEPSEEK_API_KEY` on your own computer in `.env`, optionally `DEEPSEEK_API_URL` and `DEEPSEEK_MODEL`, then run:

```powershell
python python/mcp_agent/companion_agent.py --execute
```

The entry point independently uses port **8766**, without starting the old player controller. Without `--execute`, it observes only and does not call the model or automatically act. Calls occur only for new player requests, board progress, or action failures; no polling calls during standby.

In-game, summon and check the roster first, then enter (ordinary chat requires `/buddy ai`):

```text
/buddy do @一号 收集三根草，然后回到我旁边
/buddy do @二号 收集两根树枝，然后回到我旁边
/buddy do @全体 停止
```

The sample lines mean: ask companion One to collect three grass and return; ask Two to collect two twigs and return; ask everyone to stop.

By default, only explicit `/buddy do` requests are received. Enable Chat Listening in the panel or enter `/buddy ai` to send work by starting chat with `@伙伴名` (companion name) or `@全体` (everyone, also `@all`). Ordinary chat is sent as usual. Short targeted commands such as `@全体 停止` (everyone stop) interrupt immediately without waiting for the model. Disable the switch or enter `/buddy ai off`. Companions respond through their own talker, and owner-local chat displays `[Companion] 伙伴名字：...` (companion name).

Messages mentioning a companion trigger background planning. Companions continue executing their existing boards; the model can reply only or update the board after the current action settles. Stop and Stay or `/buddy stop` immediately stop designated companions; `/buddy do` preserves explicit instructions. Companions respond and resume following after their own contribution, not necessarily the whole team goal. Model confirmation is limited to three reviews; consecutive failures are also bounded to avoid repeated wasted tokens.

## First-version capability scope

- Owner identity comes from the actual RPC-sending player. Each player may bind two uniquely named companions. Names are set when summoned, 1–12 characters, without spaces or @, excluding `全体` / `all` / `自己`. Query using `/buddy list`.
- Follow, standby, stop, move to nearby land coordinates.
- Pick up nearby items and gather allowlisted resources such as grass, twigs, ordinary berry bushes, carrots and reeds. Only an actual backpack increase counts as success.
- Independent health, hunger, sanity, inventory, owner distance, nearby resources and execution-state telemetry per companion.
- Equip carried items, chop ordinary trees with an axe, mine ordinary rock/gold/ice deposits with a pickaxe, and pick up actual drops.
- Query each companion's native recipes and technology; craft ordinary items and place buildings on land, including intermediate rope, boards and cut stone. Verify actual inventory increase for crafting and entities in the correct area for construction.
- Local DeepSeek and the original client share goal boards and completion confirmation: priority, dependencies, at most six tasks per member, two focused tasks, scheduled starts. Collection quantity is the target total in that companion's backpack; "collect three more" lets the model determine the target from current quantity. Order is expressed by `depends_on`.
- Material inventory goals allow local search by default; the model may set `allow_search:false` for nearby-only gathering. Actual movement time and distance count against shared search budget. On depletion, cooldown starts and spatial memory is retained. Discovering resources or arriving at a destination is not collection completion.

The first-version document lists cooking interactions, active lighting, setting/returning home, combat, full-map exploration and complete night/survival strategy as **not yet migrated**. Chests and crock pots can be built as ordinary recipes; the model explains limitations. Real health and hunger still apply; validate in a safe daytime area first. Later mainline reports additional capabilities, so use the current root README and source for current support.

Version 0.6.4 updates Python and Lua; re-enter the world and restart Python. [Actions and live-testing notes](../../docs/COMPANION_ACTIONS.md) (Chinese).

Ordinary actions run at most eight seconds. Returning to seen buildings runs at most 300 seconds and stops after 20 consecutive seconds of no progress. The server stops actions and holds standby after losing client heartbeat for four seconds. Leaving the world unbinds the owner. Ownership, names, location, inventory, equipment, and vanilla character state save with the world. After loading, companions wait in place and may be recovered via Recall Selected or `/buddy summon 名字`. Ghosts may be deleted from the panel. Tasks and chat listening restart after loading. Saves and manual following need no Python. If model control disconnects, the client stops AI tasks. Surface and caves save independently, and companions cannot yet follow across caves.

## MCP and logging

```powershell
python python/mcp_server/companion_server.py
```

This STDIO MCP service should be launched by the MCP client, not simultaneously with `companion_agent.py` on port 8766.

| Tool | Purpose |
|---|---|
| `buddy_observe(buddy_id?)` | Without ID returns team; otherwise current instruction, local perception and observation ID of that companion |
| `buddy_action(op, observation_id, args?)` | `summon/follow/stay/stop/move/collect/equip/unequip/work/craft/place/search/visit_building/give_owner/drop_item/deposit/withdraw`; `bind` is a compatibility alias; queues only, not completion |
| `buddy_places(query?,building_id?,offset?,limit?)` | Query building memories actually observed by the companion |
| `buddy_storage(container_guid?)` | Read slots and availability of nearby chests; does not open or transfer |
| `buddy_recipes(revision, binding_token, query?, recipe_id?, offset?, limit?)` | Query current companion's server-side recipes; validate ownership and instruction revision; read-only |
| `buddy_result(action_id)` | Query `queued/running/completed/failed/interrupted` |
| `buddy_reply(text, revision, message_id, finish?, buddy_id?)` | Make the designated companion speak; completion ends only that companion's contribution and resumes following |

The other action, result, recipe, building and storage tools accept `buddy_id` too; it is required when two companions exist. Observation IDs, binding tokens, action results and transfer receipts are isolated by companion.

`move` uses `{x,z}`; `collect` uses `{target_guid}`. Only GUIDs from current observation may be used. Server rechecks positions and actions. `follow` completion only indicates entering follow behavior; verify arrival using `owner_distance`.

`search` uses `{point_id,x,z,products:["cutgrass"],timeout_seconds:8}`. Only destinations supplied by current perception are allowed; each step is at most 20 units and eight seconds; the server rechecks land, direct path, and perceived dangers. Discovering the target resource ends the search step, handing confirmation and gathering to the task layer. `resource_found/search_leg_arrived/search_leg_timeout` are not inventory-task completion.

Game logs use prefix `[JEV_COMPANION]`. The local terminal displays named companion task tables, `companion_plan_requested` and error types. HTTP measurements go to `logs/companion_transport.jsonl`, without request bodies or model keys.

Local `logs/companion_agent.jsonl` records plan requests, accepted tasks, actual observed yield and inventory counts, action IDs, results and specific failure reasons, without model keys or raw player chat. Multiple companions add `team_plan_requested/team_plan_adopted`, with `buddy_id` on events. Match resource entity names to inventory products using current observations (e.g. `grass → cutgrass`, `sapling → twigs`). If resources are missing, prioritize local search. If disabled or lacking safe new destinations, explain limits and return to the team rather than accumulating three gathering failures. When search budget is exhausted, use idle board assessment and cooldown recovery, not replan for every step.
