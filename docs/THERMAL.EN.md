# Thermal safety and fire control

[Original Chinese](THERMAL.md)

The client reads `player.vitals.temperature`, `overheating`, `freezing` from native character temperature interfaces, including current overheating, warning and recovery thresholds. Report readings only when native temperature component or client replica exists; do not treat default initialization temperature as observed.

Default overheating threshold is game's 70, start avoidance five degrees before, resume below threshold by ten degrees. Character-specific overheating thresholds take precedence. `thermal.active` remains true until recovery to avoid oscillation at warning threshold.

## Refueling

Add one unit at a time. Older quantity goals allow fueling when extinguished or only embers remain; pause when low fire reached (`fire_section >= 2`) or the burning fire's level is unreadable. Pause at temperature warning or while still cooling. New percentage goals refill until conservative interval's lower bound reaches target. Stop at fourth level if unable to prove fuel exceeds 75%. Wait at least two seconds after each native fuel action for replicated fire changes before choosing next.

`refueling.targets` includes fire identity, observable intensity level, fuel percentage only when native component readable, and pause reason. Normal clients read current animation from flame effects to infer conservative fuel intervals, marked estimates; do not express ranges as exact percentages or predict remaining burn duration. Pause reasons include `fire_already_sufficient`, `temperature_too_high`, `fuel_settling`.

Pausing does not clear verified cumulative quantity or count unsubmitted fuel as completed. DeepSeek should reduce/cancel remaining fueling or schedule later check; do not force more fuel by a new task ID.

## Cooling down

Lua interrupts normal action near temperature warning. Python main loop prioritizes native `cool_down`, overriding focus and residence constraints; cooling duration does not count toward safe residence. Active enemies still take priority. Deterministic safety logic manages `cool_down`.

Avoid with two/four-unit short steps, only choosing locations farther from nearby lit campfires or fire pits. Check terrain/threats along entire path; do not first approach then route away from heat. At night without an equipped torch, verify sufficient lighting on route. If no safely lit route, equip an existing torch beside the fire then avoid it, if possible. Otherwise wait and report; do not move into darkness. Only existing torch-equipment logic is used, without additional lantern/miner hat support.

Recheck during movement; stop if route invalid. Temporarily avoid stuck destinations and choose another. Completing one avoidance step does not prove temperature recovered; await recovery threshold before continuing board. If no nearby fire is visible, do not guess heat source or avoidance coordinate; report `no_safe_lit_cooling_route`.

DeepSeek prompt makes clear that ordinary standing near fire does not automatically heal. Evaluate health loss against actual temperature, threat and action results.

## Logs and updates

`logs/mcp_timing.jsonl` records each round's `temperature`, `overheating`, `freezing`, `heat_warning_threshold`, `thermal_status`, `thermal_reason`, and up to four nearby fires' `fire_state`. Unreadable temperature is null. Transport performance logs add `thermal_ms` and `refueling_ms` to measure new checking cost.

After updating Lua/Python re-enter world and restart Python controller. Offline tests include `tests/thermal_spec.lua` and `python/tests/test_thermal.py`; live game still needs flame animation replication, night lighting boundaries and cooling effect checks.
