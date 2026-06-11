# Session: Wire `gemma4:26b-a4b-it-q4_K_M` into OpenClaw

**Date:** 2026-06-11 10:42 (worlock)
**Goal:** Get the Ollama model `gemma4:26b-a4b-it-q4_K_M` driving OpenClaw as the default agent model.
**Result:** ✅ Working end-to-end. Model is registered, set as default, and completes plain + tool-calling agent turns through the OpenClaw gateway.

---

## Environment
- **Ollama** 0.22.1, `http://127.0.0.1:11434`
- **OpenClaw** 2026.6.1 (2e08f0f), config at `~/.openclaw/openclaw.json`, gateway = local systemd (`openclaw-gateway.service`, loopback `127.0.0.1:18789`)
- **GPUs:** RTX 5080 16 GB + RTX 3080 10 GB (~26.5 GB combined)

## The model
- `gemma4:26b-a4b-it-q4_K_M` — 25.8B-param MoE, ~4B active params, Q4_K_M, 17 GB on disk.
- `/api/show` capabilities: `['completion','vision','tools','thinking']`.
- Native context length: 262144 (`gemma4.context_length`).
- **Raw tool-call test passed** before any config change: `/api/chat` with a `get_weather` tool returned a clean `tool_calls` entry (`{"city":"Austin"}`, `done_reason: stop`). This was the critical gate — OpenClaw requires tool calling.

## Investigation findings
- The model was already pulled and GPU-loaded, but **absent from OpenClaw's `.models.providers.ollama.models[]`** (31 entries; only `gemma4:31b-it-q4_K_M` of the gemma family was listed).
- Original default: `.agents.defaults.model.primary = ollama/deepseek-r1:8b-tools`.

## Changes applied to `~/.openclaw/openclaw.json`
Backup first: `openclaw.json` → `openclaw.json.pre-gemma26b`.

1. Appended a model entry (mirrors the `gemma4:31b-it-q4_K_M` shape, `reasoning: true` because the model reports the `thinking` capability):
   ```json
   {
     "id": "gemma4:26b-a4b-it-q4_K_M",
     "name": "gemma4:26b-a4b-it-q4_K_M",
     "reasoning": true,
     "input": ["text"],
     "cost": { "input": 0, "output": 0, "cacheRead": 0, "cacheWrite": 0 },
     "contextWindow": 65536,
     "maxTokens": 8192,
     "params": { "num_ctx": 65536 }
   }
   ```
2. Set `.agents.defaults.model.primary = "ollama/gemma4:26b-a4b-it-q4_K_M"`.

Edited via a Python `json.load`/`json.dump` round-trip (not `openclaw config set`) to preserve file structure. `openclaw config validate` → `Config valid`.

## Gotchas encountered (important)

1. **Gateway is a long-running daemon — config edits need `openclaw gateway restart`.**
   `openclaw agents list` reads config from disk (showed gemma immediately), but agent turns ran through the in-memory gateway, which kept using the old default. The `--json` `executionTrace.winnerModel` field is the source of truth for which model actually ran — it exposed `deepseek-r1:8b` until the gateway was restarted.

2. **Sessions pin their model at creation.** The default `agent` invocation reuses the existing `main` session, which was pinned to the old model. Use a fresh `--session-key` (or new `--session-id`) to pick up a new default.

3. **Context size vs OpenClaw's compaction floor — the real blocker.**
   `.agents.defaults.compaction.reserveTokensFloor = 20000`. The plan originally chose `contextWindow = 32768` (the size the model was loaded at). With a 20k reserve floor, that leaves only ~12k for OpenClaw's system prompt + tool definitions, which already exceed it. A fresh turn instantly overflowed and the compactor errored:
   `CLI transcript compaction failed for ollama/gemma4:26b-a4b-it-q4_K_M: Already compacted`
   ("already compacted" = nothing left to compact but still over budget). The working `deepseek-r1:8b` entry has `contextWindow = 131072`, so it never hit this.
   **Fix:** raised gemma's `contextWindow`/`num_ctx` to **65536** (≈45k budget after the 20k floor). This deviates from the original 32768 decision because 32768 is functionally broken with OpenClaw's compaction floor.
   **Update (later same day):** bumped to **73728** (≈72K) on user request — ≈53k budget after the floor. Still loads 21 GB, 100% GPU (13.0/16.3 + 7.7/10.2 GB), no CPU offload. Config snapshot before this change: `openclaw.json.pre-72k`.

## VRAM at 65536 ctx
`ollama ps`: 21 GB, **100% GPU** (no CPU offload). Per-GPU: 12.9/16.3 GB (5080) + 7.7/10.2 GB (3080). Comfortable headroom; 262144 native would not fit and was avoided.

## Verification (all passed)
- `openclaw config validate` → valid.
- `openclaw config get agents.defaults.model.primary` → `ollama/gemma4:26b-a4b-it-q4_K_M`.
- `openclaw agents list` → `main` agent Model = `ollama/gemma4:26b-a4b-it-q4_K_M`.
- Plain turn (fresh session, after restart): `winnerModel: gemma4:26b-a4b-it-q4_K_M`, `stopReason: stop`, text "Hello!".
- Tool-capable turn ("capital of France"): completed cleanly, `winnerModel: gemma4:26b-a4b-it-q4_K_M`, correct answer "The capital of France is Paris."
- Earlier `exec`-tool turn emitted a valid OpenClaw tool call (`{"name":"exec","arguments":{"command":"ls /tmp"}}`), gated by exec-approvals (expected for non-interactive turns).

## Rollback
```
cp ~/.openclaw/openclaw.json.pre-gemma26b ~/.openclaw/openclaw.json
openclaw gateway restart
```
Reverts default to `deepseek-r1:8b-tools`.

## Usage notes
- New chat sessions now default to gemma. To use it explicitly for one run: `openclaw agent --model ollama/gemma4:26b-a4b-it-q4_K_M ...`.
- TUI: `openclaw chat` (alias `aq` = `ask-local` for quick local Q&A).
- If you ever lower context back below ~28k, expect the compaction error again — keep `contextWindow > reserveTokensFloor + system/tool overhead` (~28k minimum here).
