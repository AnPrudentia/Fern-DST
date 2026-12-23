# Server-side companions

[Original Chinese document](COMPANION.md) · [Full usage instructions (historical 0.7.0 manual, English)](../mods/dst_buddy_agent/README.EN.md)

The source is in `mods/dst_buddy_agent/`; copy it to the game's `mods` directory for installation. For current mainline installation, see the [root README](../README.md).

The server only executes actions and returns state, not model calls. Each player runs `python/mcp_agent/companion_agent.py --execute` on their own computer using their own DeepSeek key. The local loopback interface defaults to 8766, separate from the older player-control program.

0.6.0 supports [two companions and unified planning](COMPANION_TEAM.md) (Chinese): `/buddy summon 一号`, `/buddy summon 二号` (example names One and Two). Use `@名字` (replace with name) to designate the target, or omit @ and let the unified planner distribute the work. The server returns the roster. Each companion uses the shared task layer and executes in parallel; commands interrupt only designated members. Re-enter the world and restart Python.

Companions and the original client are connected to the [shared planning and task layer](SHARED_PLANNING.md) (Chinese): model requests, context trimming, completion validation, and priority boards share an implementation. Companion state and server-side actions have separate adapters.

0.2.0 migrated [equipping, chopping, mining, ordinary recipe crafting and construction](COMPANION_ACTIONS.md) (Chinese). This update requires both Python and the companion Lua mod; test after re-entering the world.

0.2.4 added owner-only live map location and terrain sharing every second from companion to owner, with no team mod or model calls. Removed the owner's distance limits on recovery, task execution and following. Long-distance return detects stuck behavior using actual movement progress. Sharing stops when unbound/offline; revealed terrain remains; historical tracks are not backfilled; no cross-cave sharing. Single explicit movement and target validity checks are retained. Re-enter the world and restart Python after updating.

0.2.5 added server-side anti-sleep while bound and native entity following, clearing pathfinding cache when stuck. `/buddy status` and server `follow_state` logs show distance, sleep and path state. Re-enter the world after Lua updates; no model required.

0.3.0 added [server local perception and resource search](COMPANION_PERCEPTION.md) (Chinese): when materials are not nearby, Python uses safe short destinations supplied by the server to search, then resumes gathering upon discovery. The shared task layer controls budget, focus and dependencies rather than calling the model for every step. Re-enter and restart Python.

0.4.0 added [giving, dropping, waiting for supplies, and chest lookup/deposit/retrieval](COMPANION_STORAGE.md) (Chinese), retaining the shared board and real server transfer receipts. Players supply items via the native give action; companions cannot take items from their owner's backpack. Re-enter and restart Python.

0.4.1 fixed brief chest occupancy counting as failures: closing the chest resumes automatically, only 60 seconds of continued occupancy triggers replanning, and real action progress resets consecutive failures. Adds opener and wait/resume logging. Re-enter and restart Python.

0.5.0 added [seen-building memory and return](COMPANION_PLACES.md) (Chinese): remembers a Science Machine after moving away, uses native pathfinding to return via `visit_building`, and refreshes actual technology on arrival. Re-enter and restart Python; travel near a Science Machine to establish new memory.

First use `/buddy summon` to create or recover a companion, without T-mod. Then validate control using `/buddy follow` and `/buddy stay`. Start the local program and test the full command flow with `/buddy do 收集三根草，然后回到我旁边` (gather three grass, then return to me). Repeated summons reuse companions in this session. This historical document reports save persistence and cross-cave migration as not yet implemented; see current source and the root README for later changes.
