# Agent memory, context compression and external agent callbacks

[Original Chinese](AGENT_MEMORY_AND_BACKENDS.md) · [Project home](../README.md) · [MCP service (Chinese)](MCP.md) · [Shared planning and tasks](SHARED_PLANNING.EN.md)

## Core architecture: planning — coordination — execution (pluggable upper-layer agent)

The project uses strict three-layer one-way architecture, decoupling **high-level planning / memory / context management** (`python/mcp_agent/` or external agent) from **multi-character task coordination / bridge** (`python/mcp_server/` + `python/executor/`) and **native game execution** (`mods/dst_buddy_agent`).

```text
Layer 1 · Planning (custom DeepSeek Harness / Claude Code CLI / Codex CLI / DSH CLI & HTTP)
        │  Unified contract: get_planning_state / submit_task_board / send_planning_reply
        ▼
Layer 2 · Coordination (companion_server.py:8766 + python/executor/)
        │  5 Hz multi-character task coordination, prerequisites, safety monitoring,
        │  direct in-memory bridge via DirectBridgeClient
        ▼
Layer 3 · Execution (mods/dst_buddy_agent unified server mod)
           28 native Klei BufferedAction atomic actions + low-level passive avoidance (evade)
```

- **Coordination (`mcp_server` + `executor`) contains no LLM calls or long-term memory logic.** It handles deterministic multi-character task coordination, action legality validation and bridge scheduling.
- Whether planning uses the custom DeepSeek Harness or external Claude Code / Codex / DSH, all reuse the same coordination MCP interface and mod execution capabilities.

---

## 1. Claude-style active memory (`AgentMemoryStore`)

Implementation: `python/mcp_agent/agent_memory.py`; persists by default in `data/agent_memory/` (ignored by `.gitignore`).

```text
data/agent_memory/
├── global/                        # reusable cross-save strategies (playbook / user preferences)
│   ├── MEMORY.md                  # automatically maintained index
│   └── <topic>.md
└── worlds/<world_id>/             # strictly isolated by TheWorld.meta.session_identifier
    ├── MEMORY.md                  # save-specific index (camp conventions, player preferences)
    ├── <topic>.md
    ├── context_player.json        # player append-only context and compressed summaries
    └── context_companion.json     # companion append-only context and compressed summaries
```

### Four model-initiated memory tools (no `buddy_id` needed)

- `memory_search(query, scope?, limit?)`: keyword search of `global` / `world` memories.
- `memory_read(path)`: read full individual Markdown note and stale marker on demand.
- `memory_write(scope, name, description, content, kind?, source?)`: write/update topic Markdown and atomically refresh `MEMORY.md`.
- `memory_delete(path)`: delete stale or incorrect memory and refresh index.

### Five protections against memory contamination

1. **Write gate:** for writes where `source != "user"`, reject notes about runtime capability, schema or action error restrictions. These facts always come from live `supported_capabilities`.
2. **Source classification (`source: user | inferred`):** distinguish explicit player rules from model-derived generalizations.
3. **Compression amplification gate:** Pre-Compaction Memory Flush automatically retains only `source="user"` rules or `scope="world"` camp conventions. It must never automatically persist `inferred` prohibitions into `global/` (prevents bootstrap poisoning).
4. **Automatic capability-fingerprint invalidation (`capabilities_hash`):** generate fingerprint from current `target_types` / `SUPPORTED` / `capabilities` in frontmatter. After code/mod upgrade changes fingerprint, old `inferred` notes receive `[stale-capabilities: verify live or delete]`; player preferences marked `source="user"` unaffected.
5. **Control plane / data plane isolation:** wrap memory index in low-priority `<agent_memory_notes priority="low">` block; fact priority: **live capability and snapshot > latest player messages > memory notes**.

---

## 2. Modern context compression harness (`ContextHarness`)

Implementation: `python/mcp_agent/context_harness.py`.

- **Append-only to protect prompt cache:** replaces fixed three-round rolling window with complete dialogue rounds appended persistently by `world_id`.
- **Compression triggered by actual `prompt_tokens`:** default 128,000-token window (override `CONTEXT_WINDOW_TOKENS`), triggers at 75% (96,000) or character cap. Folds older rounds into structured `compacted_summary`, preserving latest four exactly (`keep_recent=4`).
- **Pre-Compaction Memory Flush:** select zero to two truly durable player rules/camp conventions to write to `MEMORY.md` during compression.
- **Offline/error degradation:** if compression request fails, fall back to deterministic summary without interrupting main loop.

---

## 3. Event-driven external agent callbacks (`--backend`)

Implementation: `python/mcp_agent/external_backends.py`. Original document covers player and companion modes; legacy player entry points may be archived in current mainline.

```powershell
# Default: lightweight custom DeepSeek Harness
python .\python\mcp_agent\companion_agent.py --execute
python .\python\mcp_agent\mcp_agent.py --loop --execute

# Claude Code CLI (stdin parameters, automatically resume session by world_id)
python .\python\mcp_agent\companion_agent.py --execute --backend claude
python .\python\mcp_agent\mcp_agent.py --loop --execute --backend claude

# Codex CLI (exec --json -, automatically resume thread by world_id)
python .\python\mcp_agent\companion_agent.py --execute --backend codex

# Antigravity CLI (agy --output-format json --json-schema -p; resume by world_id, supports --backend-effort)
python .\python\mcp_agent\companion_agent.py --execute --backend agy --backend-effort low

# DSH CLI (dsh-tui run --output-format json, stdin parameters, resume via --session-id) or local HTTP callback
python .\python\mcp_agent\companion_agent.py --execute --backend dsh
python .\python\mcp_agent\companion_agent.py --execute --backend dsh-http --dsh-url http://127.0.0.1:PORT/path
```

- **Launch external process only for an event requiring planning.** Immediately terminate obsolete background subprocess on new player instruction.
- **Windows compatibility:** `claude` / `codex` pass large state JSON through `stdin`, avoiding `cmd.exe`'s 8,191-character limit, and resolve `.ps1` to same-directory `.cmd`/`.exe`.
- For GUI desktop clients (DSH desktop/Codex App), mount `mcp_server.py` or `companion_server.py` in GUI MCP configuration. Consult the current mainline README for entry points.

---

## 4. Capability alignment and execution improvements

- **Player side (`dst_player_agent`):**
  - Explicit `equip` / `unequip` / `eat` / `drop_item` goals and native client execution (main and overflow backpack).
  - Align with companion **`dialogue_revision` asynchronous background planning**: normal `@自己 ...` messages during task execution don't interrupt current action; only explicit `停止/暂停/取消` or HUD pause stops immediately.
  - Container operations extended to `treasurechest` / `dragonflychest` / `icebox`, supporting `transfer_count` (1..40) bulk transfer.
- **Companion side (`dst_buddy_agent`):**
  - Adds `refuel` (count and percentage maintenance, wet fuel), `set_home` / `return_home` / `stay_home` (duration and `end_at`), `hunger_ratio` (avoid food reserved for tasks), `cook_meal` (`buddy_meals` lookup + load/cook/harvest), `ignite_tree` (evergreen/birchnut/twiggy, immediately retreat from flame; chop burnt tree after fire finishes for charcoal), custom `move_to.arrival_radius`, relative building placement `structure.placement` (stone fire pits exempt from four-grid wildfire exclusion zone).
  - Container operations support unified `building_id`, extend to `icebox` / `dragonflychest`, and bulk transfer within one open-chest cycle.
  - Merge/remove historical redundant `companion_team_*` and `action_sequence.py`; both ends reuse `planning_client.run_planning_loop()`.
