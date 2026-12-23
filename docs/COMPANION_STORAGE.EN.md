# Companion item handoffs and chests (0.4.2)

[Original Chinese](COMPANION_STORAGE.md) · Historical version notes.

Players actively give items through the vanilla give action. Binding opens the companion's native receiving state, using vanilla player trader; items enter actual inventory, without calling the model. Release restores the receiving state this mod opened. No interface reads or extracts owner backpack items.

## Board targets

| Target | Completion condition |
|---|---|
| `give_owner {prefab,count}` | Approach actual RPC owner, vanilla give succeeds, confirm both real quantities change; cumulative delivery of count items |
| `drop_item {prefab,count}` | Drop count items on land at companion's feet; verify actual dropped entity and backpack decrease; not proof owner received them |
| `receive_item {prefab,count,timeout_seconds?}` | Approach owner and wait for supplies until total companion backpack reaches count; default 120 s, configurable 10–600 s |
| `inspect_storage {container_guid}` | Contents of this chest known in current observation |
| `deposit {container_guid,prefab,count}` | Cumulatively deposit count actual items into specified chest |
| `withdraw {container_guid,prefab,count}` | Cumulatively withdraw count actual items from specified chest |

Each target has `type`. Dependencies, priority, focus and `start_at` use the shared task layer. Wait for materials before crafting by using `receive_item` in crafting task's `depends_on`. If the player drops materials, use ordinary `inventory` pickup goal.

Give/store/retrieve/drop count is cumulative actual quantity executed by that task, unlike inventory targets' current holdings. Changing a task's quantity revises the cumulative target; retain ID through replanning. A genuinely new repeat request should use a new ID. "The chest already has three grass" cannot prove "deposit three grass" completed.

## Execution and observation

Server observes up to eight ordinary chests or dragonfly chests within 20 units. `containers` contains GUID, location, distance, slots, empty slots and quantities. Closed chests may be observed directly by server. Chests opened by others, burnt or inaccessible are marked `contents_known:false`, not empty. Each chest returns up to 40 slot entries; `items_complete` indicates completeness.

The owner opening a chest counts as occupancy. 0.4.1 waits locally for `chest_busy`, rechecks after closing and continues the original cumulative transfer without failure or individual model calls. Race conditions in which occupancy occurs after submitting transfer also wait rather than immediately retransmit stale observation. Replan only after 60 continuous seconds occupied without progress; a successful transfer resets the wait timer. Disappeared, burnt and full chests are handled separately.

Busy snapshot `busy_openers` returns opener GUIDs and `is_owner`, plus native `opener_count`. Logs `storage_wait/storage_resume` record entering and leaving wait. Actual action progress resets consecutive failure count; brief occupancy does not accumulate into "stop after three failures."

Enter within three units before transfer, recheck player life, chest entity, occupancy, items and capacity. Giving only targets actual owner. Sources limited to companion main backpack and worn backpack, excluding equipped items, mouse-held items, locked slots and nested container contents. No automatic overflow drop when receiver is full/rejects; restore a removed item after failed chest insertion. Native container filters, stacking, and open/close rules apply.

0.4.2 automatically `unequip`s into backpack when the only target item for giving/dropping/storing is an equipped tool, then continues the original handoff. Spare unequipped tools can go directly. Unequip does not count as handoff. Newly crafted tools can automatically equip; "craft an axe and give it to me" can now craft, unequip and deliver without intermediate replanning. If space is insufficient or unequip disallowed, retain equipment and report. Equipment that must drop on ground when unequipped, such as backpack itself, is not automatically stored.

Each low-level transfer moves one item, using `{prefab,total_count,task_key}`; chest operations additionally use `container_guid`. Server writes cumulative receipts from actual changes; retransmitted actions stop transferring when total reached. Python merges results and snapshot receipts without duplicate counting. A new message interrupts pathfinding or waiting and stops transfers that haven't occurred. A binding session keeps at most 128 distinct handoff task receipts; snapshots return the latest 32. Old records are not evicted to prevent duplicate execution. Receipts and bindings did not yet persist across server restart at this stage.

`buddy_storage(container_guid?)` is read-only MCP query; model-facing counterpart `query_storage` does not occupy native action queue. While waiting for player gifts, check observation and timeout only, without polling model; on timeout request plan explanation or adjustment. Chests do not yet have distant memory; iceboxes, crock pots and custom mod containers are unsupported at this historical stage. Observe a real GUID before planning operations on newly built chests.

## Game verification

Re-enter and restart local Python, then `/buddy summon`. Hold item with mouse, perform vanilla Give to companion, verify companion inventory, then separately test:

```text
/buddy do 给我三根草
/buddy do 把两块石头放到地上
/buddy do 把三根草存进旁边的箱子
/buddy do 从旁边的箱子取两块石头，然后交给我
/buddy do 等我给你两块燧石，再制作一把斧头
```

Meaning: give me three grass; drop two rocks; store three grass in nearby chest; take two rocks from nearby chest and give me; wait for two flint from me then make an axe. The final task also needs the other axe ingredients; the model should specify waiting and prerequisite dependencies. Test full player inventory, full chest, other players opening a chest, and `/buddy stop` before handoff. Confirm no over-delivery, loss or continued transfers after interruption. Automation covers these boundaries; actual game behavior remains to be verified.
