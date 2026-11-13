# Antigravity Integration

`MochiCompanionLogic` (`src/BrimDeck.Core/MochiCompanionState.cs`) combines BrimDeck's live Antigravity quota monitoring with local session activity and optional hook events.

## 1. Antigravity Quota Mood
`ExtractAntigravityRemainingPercent` reads the minimum remaining percentage across all `ProviderId.Antigravity` quotas:
- **Energetic** (`≥ 50%` left): Normal idle + occasional happy micro-emotes and proud celebration on task finish.
- **Normal** (`30%–49%` left): Standard idle behavior.
- **Low / Critical** (`< 30%` / `< 15%` left): Idle state transitions to `RateLimit` (tired eyes + sweat droplets).
- **Depleted** (`≤ 0.5%` left): Idle state transitions to `Sleeping` (closed eyes, breathing, floating `z`).

## 2. Local Session Activity (`.db-wal` Polling)
`MainWindow.Mochi.cs` checks `~/.gemini/antigravity/conversations` and `~/.gemini/antigravity-cli/conversations` every 1.5 seconds:
- Write within `< 6s` → `Thinking`
- Write within `6s–14s` → `Finished`
- Older than `14s` → returns to quota-shaped `Idle`

## 3. Named-Pipe Hook Protocol
`MochiAgentPipeListener` listens on `\\.\pipe\brimdeck-mochi-agent` for newline-delimited JSON events:

```json
{"coucou_kind":"agy_pre_tool","tool_name":"run_command"}
```

Supported `coucou_kind` / `event` / `state` values:
- `agy_pre_tool`, `approval`, `permission_request` → `Approval` (held up to 120s)
- `thinking` → `Thinking`
- `working`, `pre_tool_use`, `tool_use` → `Working`
- `searching` → `Searching`
- `question` → `Question`
- `error` → `Error`
- `finished`, `stop`, `done` → `Finished`
- `idle` → `Idle`
