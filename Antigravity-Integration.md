# Antigravity Integration

`NimbusCompanionLogic` (`src/BrimDeck.Core/NimbusCompanionState.cs`) combines BrimDeck's live Antigravity quota monitoring with local session activity and optional hook events.

## 1. Antigravity Quota Mood
`ExtractAntigravityRemainingPercent` reads the **best remaining percentage** across all `ProviderId.Antigravity` quota pools so Nimbus stays awake as long as at least one pool has quota left (while `ExtractExhaustedAntigravityPools` notes any depleted pools in the status detail):
- **Energetic** (`≥ 50%` left): Normal idle + occasional happy micro-emotes and proud celebration on task finish.
- **Normal** (`30%–49%` left): Standard idle behavior.
- **Low / Critical** (`< 30%` / `< 15%` left): Idle state transitions to `RateLimit` (tired eyes + sweat droplets).
- **Depleted** (`≤ 0.5%` left across all pools): Idle state transitions to `Sleeping` (closed eyes, breathing, floating `z`).

## 2. Local Session Activity (`.db*` FileSystemWatcher)
`MainWindow.Nimbus.cs` watches `~/.gemini/antigravity/conversations` and `~/.gemini/antigravity-cli/conversations` with `FileSystemWatcher`:
- Write within `< 6s` → `Thinking`
- Write within `6s–14s` → `Finished`
- Older than `14s` → returns to quota-shaped `Idle`

## 3. Named-Pipe Hook Protocol
`NimbusAgentPipeListener` listens on `\\.\pipe\brimdeck-nimbus-agent` (used by `scripts/brimdeck-nimbus-hook.mjs`) for newline-delimited JSON events:

```json
{"event":"pre_tool_use","tool_name":"run_command"}
```

Supported `event` / `state` (and legacy `coucou_kind`) values:
- `agy_pre_tool`, `approval`, `permission_request` → `Approval` (held up to 120s with interactive action pill)
- `thinking` → `Thinking`
- `working`, `pre_tool_use`, `tool_use` → `Working`
- `searching` → `Searching`
- `question` → `Question`
- `error` → `Error`
- `finished`, `stop`, `done` → `Finished`
- `idle` → `Idle`
