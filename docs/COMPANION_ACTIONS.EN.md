# Companion action migration: 0.2.0

[Original Chinese](COMPANION_ACTIONS.md) · Historical version notes.

This batch connects equipment, chopping, mining, ordinary recipe query/crafting, and land placement. Tasks still use the shared priority board; `companion_tasks.py` translates goals into server actions, while `jev_companion_actions.lua` executes using the companion's own native components.

| Goal/action | Behavior and confirmation |
|---|---|
| `inventory {prefab,count,allow_search?}` | Pick up nearby outputs first, then gather/chop/mine; local search by default when no source exists, configurable with `allow_search:false`. Complete only when companion backpack total reaches target. |
| `visit_building {building_id}` | Return to observed building with long-distance native pathfinding, complete after actually reaching within 3 units and refreshing technology. |
| `unequip {prefab}` | Put the currently equipped item into main inventory/worn backpack; check actual storage and equipment state; explain full backpack or disallowed unequip. |
| `inventory {prefab,count,recipe_id}` | Craft according to the queried ordinary recipe; success requires actual inventory increase, progress counts actual output. |
| `equip {prefab}` | Equip carried usable item; complete when equipment slot actually changes. |
| `structure {prefab,recipe_id,x,z,radius?}` | Select legal land near the center; complete upon observing the structure inside the corresponding area. |
| Native `work {target_guid,work}` | CHOP/MINE, advancing actual work each time; gather drops separately. |
| Native `craft {recipe_id}` | Uses companion ingredients, learned recipes, and current technology. No console or free item spawning. |
| Native `place {recipe_id,x,z,radius?}` | Center within 12 units of companion, radius 2–8 (default 6), points within 20 units of companion, recheck native placement conditions. |

Chopping is limited to common evergreens, birchnuts, twiggy trees, etc.; mining covers ordinary stone, gold, flintless and ice deposits. Structures and arbitrary other workable entities are not mineral targets. Equip a suitable tool first if available; otherwise ask DeepSeek to plan prerequisites rather than perform work from nothing.

## Recipe queries

The model's `query_recipes` uses local MCP `buddy_recipes` to query the server's recipes for the currently bound companion. Reuses shared query parameters and model tool descriptions, supporting ID, product, localized name and pagination. Queries are read-only and do not craft for a player or companion.

Returns ingredients, carried amounts, shortfall, technology, learned/prototyping status, supported scope and current feasibility. Ordinary recipes missing materials or technology may be future goals with prerequisite dependencies, checked again on execution. Use actual product IDs, e.g. `researchlab` for Science Machine, not the old client alias `sciencemachine`.

DeepSeek explicitly plans intermediate rope, boards and cut stone. There is no solver automatically recursively crafting all ingredients. Special character costs, technology materials, skin exclusives, crafting stations and special water placement are not executed yet; return the unsupported reason.

The server continuously returns only basic and queried recipes. Watch set max 48; approximately 24 KB snapshot recipe budget and 16 KB per query encoding budget. Pagination follows actual returned positions rather than scanning/transmitting the whole crafting table each frame.

## Scheduling, completion and interruptions

Shared board retains priorities, dependencies, focus, scheduled start and actual progress. Wood gathering chooses equipment, work and pickup in sequence; successful work does not itself mean wood was obtained. Same for minerals. Recipe ID, product, and placement type must agree.

Building completion has spatial constraints: a similar building elsewhere cannot satisfy the area goal. A placement action requires native success and observing a new entity. Server revalidates ownership, instruction revision, materials, tools, target and location each time. RPC retransmission does not duplicate crafting, and new messages can stop old actions.

Replan if prerequisites are unmet; repeated lack of progress has a limit. If no nearby target resource, default to [local search](COMPANION_PERCEPTION.EN.md); if disabled or no safe new destinations exist, explain limits and rejoin. Neither querying nor crafting reads owner inventory or unlocks unauthorized technology.

## Live testing

Install the newer mod, re-enter, restart `python python/mcp_agent/companion_agent.py --execute`, bind with `/buddy summon`, and test in sequence:

```text
/buddy do 做一把斧头，砍树收集3个木头，然后回来
/buddy do 做一把鹤嘴锄，挖矿收集3个石头，然后回来
/buddy do 在我附近建造一台科学机器
/buddy do 到科学机器旁边制作一块木板和一根绳子
```

These mean: craft axe, chop and gather three logs, return; craft pickaxe, mine three rocks, return; construct a Science Machine nearby; make one board and one rope beside it. Actual visible resources/buildings and required ingredients are necessary. During execution send `/buddy do 先停下，回来` (stop first and come back) to verify interruption.

Chests and crock pots can be built with ordinary recipes. 0.4.0 adds [transfers and chest storage](COMPANION_STORAGE.EN.md). At this historical stage, cooking interaction, home/residence, whole-map exploration, active ignition, and full night/combat/survival strategy were not yet migrated. Companion saves and cave migration retained prototype limits.

## Eating

Use game chat to tell a particular companion to eat its own food, e.g. `@大肥鱼 吃两个多汁浆果` (companion name: eat two juicy berries). Board task: `{"id":"eat_berries","type":"eat","prefab":"berries_juicy","count":2}`; omit `count` to eat one. Game applies character diet rules and negative effects normally.

Companion observation `foods` provides each stack's `prefab`, `count`, `hunger_delta`, `sanity_delta`, and `health_delta` per item. Deltas account for freshness and ordinary eating multipliers; actual result depends on attribute caps and special food effects. Count only successfully executed native eating actions.
