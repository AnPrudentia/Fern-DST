# Companion memory of observed buildings and return (0.5.1)

[Original Chinese](COMPANION_PLACES.md) · Historical version notes.

Companions previously returned only buildings within 20 units, and ordinary `move` only accepted coordinates within 20 units. After leaving a Science Machine to gather materials, even a model remembering its old coordinates could not return through one long-distance `move_to`. This led to erroneous searching for or rebuilding the Science Machine.

## Observation and memory

When generating companion observations, the server remembers buildings actually seen by that companion, at most the 64 most recently observed. Memory is bound to the companion entity, survives new player messages and local Python restart, but not server restart or companion regeneration. It does not read the player's map or scan the entire world for Science Machines.

`places.buildings` includes `id/guid/prefab/name/x/z/last_seen_at/distance/status/arrived`. ID is `building:<GUID>` for this server session. Far away without reobservation, status is `unconfirmed` and last seen position remains. Moving outside observation range or dropping from a truncated list is not evidence of demolition. Mark `missing` only when an explicit visit establishes the entity was deleted; unavailable states such as burning are separate. A nearby building of the same type is not the original.

`buddy_places(query?,building_id?,offset?,limit?)` is a read-only MCP query. DeepSeek's tool is `query_places`, directly reusing `common.places.query_places` filters and pagination. Log fields `known_building_count/recent_buildings` report memory count and recent statuses to distinguish never seen, distant unconfirmed and confirmed missing.

## Return and crafting

Board goal `visit_building {building_id}` also names the native action parameters. Python, MCP and server verify it is actually remembered; no arbitrary unseen GUIDs or model-invented coordinates.

Server uses native `GoToEntity` to approach, confirming arrival within three units and permitting returns from beyond 20 units. Ordinary `move_to` retains its 20-unit cap. Stop after 20 seconds without actual progress; path clearing/retry after five seconds without progress (allow 15 seconds when waiting for native path search). Maximum journey 300 seconds. New messages, stop and lost heartbeat still interrupt. Building memory does not guarantee reachability, and does not provide a full-map graph or cross-water planning.

On arrival refresh the companion's actual technology range. Crafting requiring technology uses `depends_on` for the return task. Prototyping still depends on current recipe, material and technology telemetry; arrival does not directly unlock recipes or grant free materials. The prompt prioritizes returning to known sufficient technology buildings instead of rebuilding directly due to distant unconfirmed status.

0.5.1 includes matching `building_arrived` ID, arrival flag and distance receipt in task completion history, preventing repeated returns if subsequent observation briefly moves outside the range boundary. Other building receipts, failures or unconfirmed arrivals cannot complete that goal. Subsequent crafting independently checks latest technology and materials.

This migration covers building memory and return, not home setting, residence, or searching for unseen buildings. Long-distance chest operations require returning first, then local operation.

## Live testing

Update mod, re-enter, restart Python, first let companion approach a Science Machine to establish new memory. Prior conversations are not evidence of server-observed buildings. Move companion beyond 20 units and enter:

```text
/buddy do 回到刚才的科学机器旁，制作一根绳子
```

Meaning: return to the Science Machine we just visited and craft one rope. Ensure materials exist. Expect `visit_building` then `craft` after arrival, not blind short-step searches or rebuilding. Test interruptions, real demolition and blocked paths. Automated tests cover memory retention, permissions, long-distance movement, dependencies and technology refresh; live performance remains to be verified.
