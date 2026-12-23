# DST Hierarchical Agent (Fern-DST fork)

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

[Original Chinese README](README.zh-CN.md) · [Architecture (English)](docs/ARCHITECTURE.EN.md) · [Technical reference (Chinese)](docs/TECHNICAL.md) · [Workshop guide (Chinese)](docs/WORKSHOP.md) · [Afdian](https://afdian.com/a/wjc1207) · [Buy Me a Coffee](https://buymeacoffee.com/wjc1207) · [GPL-3.0 License](LICENSE)

> English translation of the current upstream-derived README. The [older English README](README.EN.legacy.md) is retained for historical reference, as it describes the pre-unification architecture. Implementation claims and test results below are the original project's reports, not newly verified results. Commands, identifiers, configuration values, and Chinese chat aliases are preserved.

The main branch provides one unified Don't Starve Together server-side agent mod, **`DST Buddy Agent`** ([mods/dst_buddy_agent](mods/dst_buddy_agent)), and a three-layer hierarchical architecture under `python/`: **Planning** (`mcp_agent`) → **Coordination** (`mcp_server` + `executor`) → **Execution** (atomic Lua actions).

| Mod | Form and role | Installation |
| --- | --- | --- |
| **DST Buddy Agent** | **Unified server-side agent mod (only recommended mainline mod, v0.9.0+)**. One mod supports AI control of the player's own character (`/buddy self`, `@自己`) and summoning one or two nameable AI companions (`buddy1`/`buddy2`). Supports local vision (`scan_radius`) and optional simulated latency (`action_delay_ms`) for benchmarks. See [architecture](docs/ARCHITECTURE.EN.md#architecture-decision-unified-server-side-agent-core-and-configurable-simulation-constraints). | [Quick start](#quick-start-unified-server-side) |
| **Historical client-only archive** | Fully decoupled and moved to [`archive/`](archive/README.md): the original client-only mod `dst_player_agent`, renamed `player_server.py`/`player_agent.py`/`player_bridge.py`/`player_planner.py`/`player_probe.py`, and independent test suite. | [Historical archive](#historical-archive-archive) |

An experimental hierarchical agent for Don't Starve Together. The **planning layer** (DeepSeek / external agent) maintains a prioritized multi-goal board. The **coordination layer** (MCP service + 5 Hz deterministic coordinator) schedules multi-character tasks, prerequisites, exploration memory and safety monitoring, waking the planner when exceptions require replanning. The **execution layer** (server-side Lua mod) executes 28 atomic actions at Klei's native action layer and verifies their effects.

Completed milestones reported upstream: [survive the first night](https://bilibili.com/video/BV1aehE6DEji) · [make a Science Machine](https://www.bilibili.com/video/BV1mFaV6aEQ2) · [make a Science Machine v2](https://www.bilibili.com/video/BV1pRnR62Ex3) · companion-mode gameplay: [spend a day in DST with two AI teammates](https://www.bilibili.com/video/BV187Wb6oEUU).

## Quick start (unified server-side)

1. Copy `mods/dst_buddy_agent` to Don't Starve Together's `mods` directory and enable **DST Buddy Agent** in the game's Mods menu. If subscribed through Steam Workshop, open its directory and run `1_install_agent.bat/.sh`; cloning is unnecessary.
2. Copy `.env.example` to `.env` and fill in `DEEPSEEK_API_KEY`. Do not share or commit `.env`.
3. Python 3.11+ is required. Run in the project directory (you can also install in your own virtual environment):

```powershell
python -m pip install -r python/requirements-mcp.txt
$dstMods = "C:\Program Files (x86)\Steam\steamapps\common\Don't Starve Together\mods"
python .\python\mcp_server\companion_server.py --configure-only --write-mod-config (Join-Path $dstMods "dst_buddy_agent\scripts\jev_companion_config.lua")
```

4. Open PowerShell in the project directory and launch the control loop (it supports both `/buddy self` player control and `/buddy summon` companions; alternatively print the `/buddy pair` code and paste it into in-game chat to pair):

```powershell
python.exe .\python\mcp_agent\companion_agent.py --execute
```

Press `Ctrl+C` to stop. You can also double-click the root `setup_and_run.bat` (on macOS/Linux run `./setup_and_run.sh`) for one-click dependency setup and startup.

The [MCP server](docs/MCP.md) (Chinese) provides pure game I/O. The layer above can connect a custom DeepSeek Harness, use `--backend claude|codex|dsh|dsh-http` for event-driven callbacks to an external agent CLI, or mount the MCP service directly in the DSH / Codex desktop client. See [agent memory, context compression and external backend callbacks](docs/AGENT_MEMORY_AND_BACKENDS.md) (Chinese).

[Character control HUD and chat](docs/DIALOGUE.md) (Chinese): use the right side of the game to switch command/autonomous mode, edit long-term goals, or pause control. Once chat listening is enabled, send `@自己 需求` (where `自己` means self and `需求` means request). New messages during execution are planned asynchronously in the background and applied smoothly. Explicitly sending `停止/暂停/取消` (stop/pause/cancel) or clicking pause immediately returns control.

[Server-side companions and player control](docs/COMPANION.EN.md) support both **player control (`/buddy self`, `@自己`)** and [joint planning for two named companions](docs/COMPANION_TEAM.md) (Chinese). `/buddy summon 名字` (replace `名字` with a name) creates and binds a Wilson without another mod. Address `@自己`, `@名字` or `@全体` (self/name/everyone); each character executes independently.

Supported actions include following (companions), picking up/gathering, equipping/unequipping, chopping, mining, crafting/building, bulk storage and retrieval from chests/iceboxes/dragonfly chests, adding fuel (campfires/endothermic fires and nitre), setting and returning home, multiple crock pot dishes (meatballs, ratatouille, pierogi, bacon and eggs, meaty stew, honey ham, honey nuggets, taffy, trail mix and dragonpie), burning trees for charcoal, basic combat and protection (automatic armor/weapon changes, retreat at low health), healing (`heal` / `health_ratio`), full four-season survival and autonomous emergency response (`thermal_comfort`: automatically craft and wear winter hats/straw hats/pretty parasols, make and heat/cool thermal stones `heatrock`, build campfires or endothermic fires, shelter from spring rain and dry out, and trigger emergency replanning when freezing, overheating or soaked). Mod settings provide local vision `scan_radius` (10/15/20) and optional `action_delay_ms` (0–350 ms) to simulate client constraints. Model costs are paid by each client using companions. See [action testing notes](docs/COMPANION_ACTIONS.md) (Chinese).

[Shared planning and task layer](docs/SHARED_PLANNING.md) (Chinese): clients and companions share model requests, context and completion rules, the priority board and task scheduling, with separately adapted state and actions.

[Building memory, visiting buildings, setting/returning home](docs/PLACES.md) (Chinese) are scheduled through the priority board.

[Map-based site selection and coordinate navigation](docs/MAP_SELECTION.md) (Chinese): DeepSeek inspects the observed map with world coordinates as needed and selects candidate camp sites; `move_to` navigates safely, then buildings are constructed and home is set after arrival.

[Refueling campfires and fire pits](docs/REFUELING.md) (Chinese): DeepSeek specifies the building, common fuel and quantity; native actions execute and verify each fuel item, including reigniting extinguished fires.

[Camp building placement constraints](docs/PLACEMENT.md) (Chinese): construction tasks bind to an existing building anchor and radius, travel there before building, and cannot be satisfied by the same building type outside that range.

[Task timing and residence](docs/TASK_TIME.md) (Chinese): ordinary tasks may specify a start time. Residence tasks return home on schedule, remain for a specified game duration or until dusk/dawn, and can perform compatible work in range. Hunger goals may use `duration` to monitor and eat during a specified game interval. [Refueling](docs/REFUELING.md) supports percentage targets and ongoing maintenance, with the client showing conservative estimate ranges.

[Performance and FPS logging](docs/PERFORMANCE.md) (Chinese): by default, record client FPS estimates every five seconds instead of automatically printing the entire state.

[Thermal safety and fire control](docs/THERMAL.md) (Chinese): record body temperature and fire intensity, pause fueling as needed, and move away along safely lit routes when body temperature gets too high.

## Packaging and Steam Workshop

Run `python python/tools/package_mods.py` from the repository root to generate the following distributions:

- **Steam Mod Uploader directory (self-contained offline installation package):** `dist/workshop/dst_buddy_agent/`. Includes the Lua mod, `preview.jpg`, blank token-free configuration, one-click installers and runners `1_install_agent.bat/.sh` + `2_run_buddy.bat/.sh`, and offline `runner/` source. Workshop users need not download GitHub separately; use `/buddy setup` in-game to see the exact directory.
- **GitHub Releases one-click package:** `dist/dst_agent_runner.zip` (includes `setup_and_run.bat`, `setup_and_run.sh`, `scripts/launcher.ps1` and the local Python controller).
- **Offline mod ZIP:** `dist/dst_buddy_agent.zip`.

GitHub users can also run the upstream one-line command in Windows PowerShell or double-click `setup_and_run.bat` (macOS/Linux: `./setup_and_run.sh`). Inspect remote scripts before executing them.

```powershell
irm https://raw.githubusercontent.com/wjc1207/DST-Hierarchical-Agent/main/install.ps1 | iex
```

See [docs/WORKSHOP.md](docs/WORKSHOP.md) (Chinese) for full publication steps and bilingual store-page copy.

When upgrading from an old name, copy `scripts/jev_bridge_config.lua` (player control) or `scripts/jev_companion_config.lua` (companion) from the old installed mod directory to the corresponding new `scripts/` directory, retaining the old token. Alternatively use the new `/agent pair` or `/buddy pair` command in-game. Disable the old mod and enable the new one before entering a save.

## Tests and documentation

Offline regression tests without opening the game:

```powershell
python.exe .\python\run_tests.py
```

### Headless real-engine E2E sandbox (Klei `nullrenderer`)

Without opening DST's graphical interface, directly use the local Steam installation of `dontstarve_dedicated_server_nullrenderer_x64.exe` to run automated live regression tests in Klei's actual C++/Lua engine. It is entirely isolated in `logs/headless_sandbox/` and does not touch real saves or Steam's `mods/` directory.

```powershell
# Run 13 isolated real-engine E2E scenarios: pairing; gathering/chopping/mining; birchnut charcoal; bulk storage/delivery; fueling and meatballs; home/residence; armor/spear spider combat; pierogi and honey ham; self-control/@自己 combat with latency; winter hat/salve/warming; summer umbrella/nitre endothermic cooling; winter hat and heated stone crafting; summer straw hat/endothermic fire and spring parasol/drying.
python .\python\tools\headless_sandbox.py --suite

# Run one scenario only (with detailed action receipts)
python .\python\tools\headless_sandbox.py --suite --only ignite_tree_charcoal --verbose

# Start a persistent headless test server (127.0.0.1:8766); in another terminal connect companion_agent.py --execute for LLM integration testing.
python .\python\tools\headless_sandbox.py --serve --port 8766
```

## Historical archive (`archive/`)

The original client-only baseline mod `dst_player_agent` and single-player-client Python modules have been renamed and frozen in [`archive/`](archive/README.md), with no imports in either direction between the archive and mainline `python/`. They are no longer included in mainline `package_mods.py`.

- `archive/mods/dst_player_agent`: client-only Lua mod.
- `archive/python/mcp_server/player_bridge.py`, `player_server.py`, `player_task_service.py`: client-only bridge and MCP service (formerly `game_bridge.py` / `mcp_server.py`).
- `archive/python/mcp_agent/player_agent.py`, `player_planner.py`, `player_probe.py`, `map_view.py`, `model_state.py`: previous single-player controller, planner, and probe scripts (formerly `mcp_agent.py` / `daily_planner.py` / `mcp_probe.py`).
- `archive/python/tools/client_e2e_sandbox.py`: original six-scenario live-client E2E sandbox, using a silent 800×450 window. Run `python archive/python/run_tests.py` for independent archive regressions.

See the [technical reference](docs/TECHNICAL.md) (Chinese) for state formats, action rules, candidate pruning, exploration navigation and planning. Survival and exploration strategies can be edited in [DSTKnowledge.txt](data/DSTKnowledge.txt); ingredients, technology and craftability are queried live through `query_recipes`, so the knowledge file does not duplicate recipe tables.

Inspired by [TerraBlind](https://github.com/Reisenbug/TerraBlind).

## Support the project

The project is free and open source. If AI teammates have brought you joy or helped your research/development, consider treating the author and their AI teammates to some meatballs or supporting live LLM testing API costs:

- 🇨🇳 China: **[Afdian](https://afdian.com/a/wjc1207)**
- 🌍 International: **[Buy Me a Coffee](https://buymeacoffee.com/wjc1207)**

## License and asset notice

Source code, scripts, and documentation use the **[GNU General Public License v3.0 (GPL-3.0)](LICENSE)** (Copyright © 2026 wjc1207):

- Download, local study, modification, code reuse, and development of derivative tools are permitted.
- When distributing modified versions or derivative tools incorporating repository code, preserve the original copyright and license notices and distribute under a compatible **GPL-3.0** license.
- For closed-source integration or separate commercial authorization, contact the author.

**Artwork and third-party rights:** the open-source license applies **only to this repository's source code and documentation**. It excludes character illustrations, skin textures, and video content in `assets/`, `skins/`, `mods/dst_buddy_agent/anim/`, and `promo-video/`, and grants no third-party brand or trademark rights. Don't Starve Together and its associated game resources and trademarks belong to Klei Entertainment. Referenced fan art/characters and brand marks belong to their respective rights holders.
