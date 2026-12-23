# Chat, command mode and autonomous mode

[Original Chinese](DIALOGUE.md) · Original client-control documentation; consult current mainline setup before use.

Open Character Control on the right side of the game. Hold the unlabeled button next to it to drag vertically; its position is stored locally. If both mods are enabled, opening one panel closes the other. Switching character-control modes stops current mod actions and hands back control.

- **Command mode:** after turning on Chat Listening, enter `@自己 收集五个木头` (self, collect five logs). DeepSeek plans a task board which the executor continuously advances. When all tasks finish, DeepSeek checks the original requirement against latest state. If steps remain, plan again; only reply and go idle after confirming completion. If execution is impossible, explain the reason and pause for user input.
- **Autonomous mode:** click Edit Goal to set a long-term direction, then Start Autonomous to hand control to AI. While running autonomously, use `@自己` to supplement or adjust arrangements. On milestone completion, keep planning. `goal("长期目标")` can still set a long-term survival direction; changing the goal does not automatically enable control.

Chat listening defaults off. When enabled, only requests beginning with `@自己` followed by a space go to character control. `@伙伴名` and `@all` are handled by companion mod; ordinary chat remains normal. Game commands starting `/` are not sent to DeepSeek. Player natural language goes to game chat normally. DeepSeek speaks as current player using `TheNet:Say` and prefix `[DeepSeek]`, visible to others on server. Replies over game's 150-character limit split by UTF-8 characters and send at intervals; new instructions cancel old unsent parts. Agent replies use the native network interface directly and do not trigger replanning as new player commands.

## Interruptions

When natural-language messages arrive, Lua immediately increments control revision, stops cancellable actions and pauses board. Python invalidates old plan acceptance and, after current HTTP request returns, terminates additional old queries/retries, then handles latest message. Already-sent old HTTP calls may wait for response or 30-second timeout but cannot control the character again.

New planning includes original instruction, up to eight recent player messages, latest state, original board and progress, and last three valid planning conversation rounds. DeepSeek may preserve or change tasks and explicitly cancel obsolete ones. After pure chat reply, resume original board; if arrangement changed, continue revised board. Already started world processes such as crock pot cooking are not undone.

Do not freely explore or gather opportunistically while waiting to replan a message. Local survival safety still applies while control enabled. Command mode also avoids unrelated work while awaiting timed or blocked tasks.

Click Pause and Take Over, or enter `@自己 停止` (self stop) when listening, to immediately disable control. `暂停`, `取消`, `stop`, `pause`, `cancel` also work as short commands after `@自己`. Click Continue to retain task progress. After command completion, standby; the next message starts a new command round.

## Completion and reply protocol

A normal board may include `reply` (one line, max 256 characters). If no new board needed, DeepSeek can return:

```json
{"kind":"agent_reply","outcome":"reply","reply":"我正在收集剩余的木头。"}
```

The example reply means "I am collecting the remaining logs." `outcome` can be `reply`, `blocked` or `completed`. `completed` is command-mode-only and requires an `evidence` description of on-site evidence; acceptance rechecks no unfinished board tasks. DeepSeek judges semantic fulfillment against actual conditions, and tool success alone cannot prove completion.

Reply goes to Lua bridge via `send_agent_feedback(text, revision, message_id, finish=false)`. HTTP response uses direct UTF-8 Chinese to avoid unsupported `\uXXXX` escapes in game's JSON decoder. Deduplicate message IDs, isolate old instructions by revision; a completion reply also puts command mode into standby. Old replies cannot stop new instructions. Log fields `replan_reason=player_message` and `agent_reply outcome=...` help trace the process.
