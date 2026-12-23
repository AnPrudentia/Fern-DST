# System architecture

[Original Chinese document](ARCHITECTURE.md)

```mermaid
flowchart TB
    subgraph A["Layer 1 · Planning (mcp_agent · process 1)"]
        I["companion_agent.py + PlanningClient<br/>DeepSeek / Claude / Codex / DSH<br/>Manages context compression and long-term memory; submits priority boards by character"]
        D["External MCP host (optional)<br/>Accesses public MCP tools through stdio"]
    end

    subgraph M["Layer 2 · Coordination (mcp_server & executor · process 2 · 8766)"]
        T["Public MCP tools (companion_server.py)<br/>get_planning_state / submit_task_board / send_planning_reply<br/>buddy_observe / buddy_action / buddy_recipes / buddy_meals"]
        S["TaskService & executor.TeamRunner<br/>Validates board contracts, coordinates multi-character tasks and prerequisites at 5 Hz; drives the in-memory bridge through DirectBridgeClient"]
        B["CompanionTeamBridge + transport/http_bridge<br/>Manages snapshots, action queues, exclusive ports, and metrics by character slot"]
        T --> S
        S --> B
    end

    subgraph G["Layer 3 · Execution (DST Buddy Agent · Lua server)"]
        BC["Client layer (jev_companion_client / hud_dock / ui)<br/>Reads HUD, chat, and pairing codes; forwards player commands"]
        BS["Server-side agent core (jev_companion_server / world / actions)<br/>Executes 28 atomic actions at Klei's native BufferedAction layer and runs passive avoidance (evade)<br/>Controls player (self) and companions (buddy1 / buddy2); supports scan_radius / action_delay_ms"]
        BC <-->|"Mod RPC / teammate channel"| BS
    end

    I <-->|"stdio / MCP"| T
    D <-->|"stdio / MCP"| T
    B <-->|"Local HTTP / console bridge"| BC
```

The project uses a strict **three-layer, one-way architecture (planning — coordination — execution)**. `mcp_agent` and `mcp_server` do not import each other; `executor/` only depends downward on `common/` and `transport/`.

1. **Planning (`python/mcp_agent` / external MCP host):** responsible only for high-level decisions, memory and context compression. It submits a multi-character prioritized task board through public MCP tools and does not run the real-time loop.
2. **Coordination (`python/mcp_server` + `python/executor`):** deterministic 5 Hz coordination hub for multi-character (`self` / `buddy1` / `buddy2`) tasks, priority board maintenance, prerequisite orchestration, thermal/return-trip state monitoring. Directly operates the in-memory `CompanionTeamBridge` through `DirectBridgeClient` (no internal MCP detour), exposes MCP tools only to planning externally, and reawakens the planner for replanning on exceptions or alerts.
3. **Execution (`mods/dst_buddy_agent`):** validates and executes 28 atomic actions at Klei's native `BufferedAction` layer, with lower-level passive avoidance reflex (`evade`). It is constrained by `scan_radius` / `action_delay_ms` and returns live snapshots and receipts.

## One built-in command sequence

1. The player enables player-character control from the right-hand game HUD (`/buddy self`) or summons a companion (`/buddy summon 小威`, example name Xiao Wei), switches mode in-game or sends `@自己` / `@名字` / `@全体` (self/name/everyone) instructions.
2. `PlanningClient` in `companion_agent.py` reads live observations, memory indexes and replanning reasons for active members, calls `CompanionPlanner` or an external CLI to create a prioritized task board, and submits it to the server process via `submit_task_board`.
3. `TaskService` in process 2 (coordination) validates the contract and delegates to `executor.TeamRunner` / `CompanionTasks` / `PriorityBoardExecutor` for deterministic 5 Hz coordination of multi-character tasks and prerequisites, decomposing them into atomic actions written directly to `CompanionTeamBridge`. Lua execution (`jev_companion_actions`) runs them at Klei's native `BufferedAction` layer (including seasonal survival, healing, combat, cooking, construction).
4. When receipts return, `TeamRunner` refreshes board progress. Extreme cold injury, overheating, wetness, or return-trip risk proactively wakes planning through `planning_state` for replanning; completion or exception triggers a short in-game report via `buddy_reply`.

## Architecture decision: unified server-side agent core and configurable simulation constraints

To avoid maintaining duplicate client-side and server-side Lua implementations of each new function (combat, multi-recipe cooking, medical healing, seasonal survival), the project consolidated into a **unified server-side agent core** starting with `DST Buddy Agent 0.9.0`.

- **One mod, both forms:** `DST Buddy Agent` ([mods/dst_buddy_agent](../mods/dst_buddy_agent)) supports **player control** (`self` slot, `/buddy self`, `@自己`, or the HUD's self-control button) and **up to two AI Wilson companions** (`buddy1` / `buddy2`). All three use the same server-side `BufferedAction` executor and state machine, share camp memories, and are scheduled by the same Python coordination and planning layers. Updating once adds capability to both player control and companions.
- **Pure local vision boundary + configurable simulated latency (benchmark compatibility):**
  - The server perceives surrounding world and enemies strictly via the local entity scan radius `scan_radius` (mod options `10 / 15 / 20`, default `20`). Reading unexplored terrain or full-map coordinates is prohibited.
  - Mod option `action_delay_ms` (`0 / 100 / 200 / 350` ms, default `0`) injects action execution delay server-side to reproduce client network round-trip latency constraints on local/headless servers for evaluations and ablation experiments.
- **Fully decoupled client-only historical baseline ([`archive/`](../archive/README.md)):** original client-only `dst_player_agent` and single-player client components renamed `player_bridge.py` / `player_server.py` / `player_agent.py` / `player_probe.py` / `player_planner.py`, frozen in self-contained `archive/`. No imports between it and mainline `python/` in either direction. Mainline HTTP transport infrastructure is separate in `python/transport/`, and deterministic coordination in `python/executor/`. Mainline uses [headless_sandbox.py](../python/tools/headless_sandbox.py) (Klei's official `nullrenderer`, strict reset/isolation for individual scenarios) to automate real-engine E2E regressions for 13 scenarios.
