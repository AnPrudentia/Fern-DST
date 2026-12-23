# Companion local perception and resource search (0.3.0)

[Original Chinese](COMPANION_PERCEPTION.md) · Historical version notes.

The server provides facts near the companion and executes actions. Python maintains memory and chooses search directions. The common task layer manages priority, dependencies, focus and budget. DeepSeek decides goals; deterministic logic executes search steps, without a model request for every step.

## Observation interface

Companion state in `buddy_observe()` adds `perception`:

- `cell_size:4`, `radius:20`: up to 81 nearby terrain grid samples, including `gx/gz/land/tile` and topological room type `room_type` when available. Centered on companion; does not scan the entire map.
- `points`: up to 24 short destinations, each with `id/x/z`. Candidates are on 4/8/16-unit rings snapped to grid, actual distance no more than 20. Returned only after terrain sampling and native `Pathfinder:IsClear` pass.
- `hazards`: positions and conservative avoidance radii of up to 24 nearby fire or hostile entities. Not comprehensive combat judgment or guaranteed protection.
- `resource_radius:15`: gatherable resources and work targets retain each action's native validity checks. `nearby` prioritizes closest sources of distinct products, capped at 48. `resources_complete:false` indicates truncation, not disappearance of omitted sources.

Terrain cache lasts at most two seconds, immediately refreshing on cell crossing. Hazards refresh each observation, with paths and hazards checked again on search submission. Starting inside a hazard radius requires moving away throughout the route and allowing arrival tolerance at the destination. Without native path checking, no `search` capability is offered. Owner map sharing is independent of this interface; perception does not depend on owner sight.

## Search and completion

Material inventory goals allow search by default. When no actionable source is present, Python chooses among server-provided destinations in order: remembered target resources, exploration edges supported by Klei generation priors for that resource, other unexplored edges. Within a tier prefer shorter estimated route. Mineral/tree priors require appropriate usable tools; ground flint and twigs can still be searched barehanded. A prior indicates potential generation, not current availability. Memory cap: 8192 terrain samples and 256 sources. Old sources only guide direction; reobserve before acting. Failed/timed-out destinations pause for 30 seconds. When nearby destinations only traverse observed areas, use connected known land to find other exploration edges or remembered resources. Every leg must pass server checks again and count toward the original task search budget. Stuck logs include companion coordinates, passable destination count, filtered count and paused count.

Native `search` parameters: `{point_id,x,z,products:["cutgrass"],timeout_seconds:8}`. Only accepts current destinations, at most 20 units per step and 0.2–8 seconds. Checks target resources that can advance the board up to four times a second. Stops only when the resource can be picked/gathered directly or the companion carries appropriate usable tools. Skip entities being handled by another teammate. `resource_found`, `search_leg_arrived`, and `search_leg_timeout` end only the search leg; gathering completes only when actual inventory reaches target.

Ordinary tasks can find and gather resources for other executable ordinary tasks along the way. Focus mode advances only allowed tasks and their prerequisites. Use `allow_search:false` for explicit constraints like "only gather nearby."

Actual movement time and distance are charged by the shared board. Pause after budget depletion; resume after a 15-second cooldown. Newly found local resources can end cooldown early, and observed spatial memory remains. Request DeepSeek only when budget exhaustion or similar requires assessment, not repeatedly for the same waiting arrangement. In-game chat may trigger background replanning while the companion continues the current search leg.

This is local resource search, not a full region graph, cross-water navigation, distant obstacle routing, night lighting strategy or combat avoidance. Terrain without safe new destinations may cause it to stop and explain limits; finding a specified resource is not guaranteed.

## Live testing

Update Lua, re-enter and restart `python python/mcp_agent/companion_agent.py --execute`. In daytime on safe land, with no grass within 15 units but grass slightly farther away, enter:

```text
/buddy do 收集三根草，然后回来
```

Meaning: gather three grass, then return. Check for `op:search`, then `resource_found`, actual gathering increase, and return within four units of owner. Return must not be marked complete before departure. Enter `/buddy stop` during the process to verify immediate interruption. Automated tests cover these flows; actual gameplay remains to be verified.
