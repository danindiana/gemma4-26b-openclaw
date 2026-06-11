<p align="center">
  <img src="assets/logo.svg" alt="gemma4:26b on OpenClaw" width="100%">
</p>

<h1 align="center">gemma4:26b-a4b-it-q4_K_M → OpenClaw</h1>

<p align="center">
  <img alt="model" src="https://img.shields.io/badge/model-gemma4%3A26b--a4b-58a6ff">
  <img alt="params" src="https://img.shields.io/badge/params-25.8B%20MoE%20%C2%B7%20~4B%20active-3fb950">
  <img alt="quant" src="https://img.shields.io/badge/quant-Q4__K__M-a371f7">
  <img alt="context" src="https://img.shields.io/badge/context-73%2C728%20(72K)-58a6ff">
  <img alt="capabilities" src="https://img.shields.io/badge/caps-tools%20%C2%B7%20vision%20%C2%B7%20thinking-d29922">
  <br>
  <img alt="Ollama" src="https://img.shields.io/badge/Ollama-0.22.1-black?logo=ollama&logoColor=white">
  <img alt="OpenClaw" src="https://img.shields.io/badge/OpenClaw-2026.6.1-orange">
  <img alt="diagrams" src="https://img.shields.io/badge/diagrams-Graphviz%20%C3%978-c9510c?logo=graphviz&logoColor=white">
  <img alt="license" src="https://img.shields.io/badge/license-MIT-3fb950">
  <img alt="status" src="https://img.shields.io/badge/status-live%20%E2%9C%93-3fb950">
  <br>
  <img alt="GPU0" src="https://img.shields.io/badge/GPU0-RTX%205080%20%C2%B7%2013.0%2F16.3%20GB-76B900?logo=nvidia&logoColor=white">
  <img alt="GPU1" src="https://img.shields.io/badge/GPU1-RTX%203080%20%C2%B7%207.7%2F10.2%20GB-76B900?logo=nvidia&logoColor=white">
  <img alt="placement" src="https://img.shields.io/badge/placement-100%25%20GPU%20%C2%B7%20no%20CPU%20offload-76B900?logo=nvidia&logoColor=white">
</p>

> Public repo: **https://github.com/danindiana/gemma4-26b-openclaw**

Running **Gemma 4 26B (MoE, ~4B active)** as the default agent model for the
[OpenClaw](https://openclaw.ai) agent harness, locally on Ollama, across two consumer NVIDIA
GPUs — with full tool-calling. This repo is the field writeup: a reproducible runbook, the
gotchas that actually cost time, and eight verbose Graphviz diagrams explaining the system
from the architecture down to the underlying Linux objects.

> **Status:** ✅ Live and verified (2026-06-11) — `winnerModel: gemma4:26b-a4b-it-q4_K_M`,
> tool turns confirmed through the gateway, **ctx 73728 (72K)**, **~21 GB VRAM, 100% GPU, no CPU offload**.
>
> **Host:** `worlock` — Ollama 0.22.1 · OpenClaw 2026.6.1 · RTX 5080 (16 GB) + RTX 3080 (10 GB).

---

## TL;DR

```bash
# 1. Pre-flight: does the model emit tool calls at the Ollama layer?
curl -s http://localhost:11434/api/show -d '{"name":"gemma4:26b-a4b-it-q4_K_M"}' | jq .capabilities
#   → ["completion","vision","tools","thinking"]

# 2. Register it in OpenClaw + set as default (see How-To below), then:
openclaw gateway restart                          # config is read at gateway START only
openclaw agent --agent main --session-key v$(date +%s) --json -m 'hi' \
  | jq -r '..|.winnerModel? // empty'             # → gemma4:26b-a4b-it-q4_K_M
```

Two rules that will bite you, stated once: **(1)** the gateway caches config in memory —
restart it after every edit; **(2)** keep `contextWindow` comfortably above OpenClaw's
compaction floor or every turn dies before it reaches the model.

---

## System architecture

![System architecture](diagrams/01_system_architecture.png)

The stack has three planes:

- **Control plane — the OpenClaw gateway.** A long-running systemd daemon
  (`openclaw-gateway.service`) listening on loopback `ws://127.0.0.1:18789`. It owns the
  agent runner, the per-agent **session store**, and the exec-approval socket. Crucially it
  loads `openclaw.json` **once at startup** and keeps it in memory — so disk edits do nothing
  until `openclaw gateway restart`.
- **Config — `~/.openclaw/openclaw.json`.** The source of *intent*: the model catalog
  (`.models.providers.ollama.models[]`), the default model
  (`.agents.defaults.model.primary`), and the compaction budget
  (`.agents.defaults.compaction.reserveTokensFloor`). Every write is recorded in
  `config-audit.jsonl`.
- **Inference plane — Ollama + GPUs.** Native `ollama.service` on `127.0.0.1:11434` serves
  the GGUF model, mmap'd into VRAM and split across both GPUs.

The model itself loads at **21 GB, 100% GPU** with a 73728-token context — 13.0/16.3 GB on
the RTX 5080 and 7.7/10.2 GB on the RTX 3080.

---

## What this model is

| | |
|---|---|
| **Name** | `gemma4:26b-a4b-it-q4_K_M` |
| **Params** | 25.8B MoE, ~4B active per token, Q4_K_M (17 GB on disk) |
| **Capabilities** | `completion` · `vision` · `tools` · `thinking` |
| **Native context** | 262144 (VRAM-bound — capped at **73728 / 72K** here) |
| **VRAM @ 73728** | ~21 GB: 13.0/16.3 GB (RTX 5080) + 7.7/10.2 GB (RTX 3080) |

Because only ~4B params are active per token it's fast, but note: **the KV cache scales with
layers/heads, not active experts** — so context size, not the MoE routing, is what drives VRAM.

---

## How a turn flows

![Agent turn flow](diagrams/02_agent_turn_flow.png)

One `openclaw agent` request: the gateway resolves the session (a **new** session pins the
*current* default model; an **existing** one reuses whatever model it was pinned to at
creation), builds the prompt from the system message + tool definitions + transcript, runs the
**compaction gate**, then calls Ollama `/api/chat` with the `tools[]` array. Tool calls loop
through the exec-approval gate and back into the model until a final answer is produced. The
authoritative record of *which model actually ran* is `executionTrace.winnerModel` in the
`--json` output — trust it over anything the model says about itself.

---

## How-To: register any Ollama model as the OpenClaw default

![How-to runbook](diagrams/06_howto.png)

```bash
# 0. PRE-FLIGHT — confirm tool calling works at the raw Ollama layer
curl -s http://localhost:11434/api/chat -d '{
  "model":"gemma4:26b-a4b-it-q4_K_M","stream":false,
  "messages":[{"role":"user","content":"weather in Austin? use the tool"}],
  "tools":[{"type":"function","function":{"name":"get_weather",
    "parameters":{"type":"object","properties":{"city":{"type":"string"}}}}}]
}' | jq '.message.tool_calls'        # → a clean get_weather call

# 1. BACK UP the config
cp ~/.openclaw/openclaw.json ~/.openclaw/openclaw.json.pre-gemma26b

# 2. ADD the model entry to .models.providers.ollama.models[]  (python json round-trip)
#    {
#      "id": "gemma4:26b-a4b-it-q4_K_M", "name": "gemma4:26b-a4b-it-q4_K_M",
#      "reasoning": true, "input": ["text"],
#      "cost": {"input":0,"output":0,"cacheRead":0,"cacheWrite":0},
#      "contextWindow": 73728, "maxTokens": 8192,
#      "params": { "num_ctx": 73728 }
#    }

# 3. SET it as the default
#    .agents.defaults.model.primary = "ollama/gemma4:26b-a4b-it-q4_K_M"

# 4. VALIDATE
python3 -m json.tool ~/.openclaw/openclaw.json >/dev/null && openclaw config validate

# 5. RESTART the gateway (mandatory — in-memory config is otherwise stale)
openclaw gateway restart

# 6. VERIFY with a FRESH session (existing sessions keep their old pinned model)
openclaw agent --agent main --session-key v$(date +%s) --json \
  -m 'What is 17 times 23?' | jq -r '..|.winnerModel? // empty, .finalAssistantVisibleText? // empty'
```

Edit the JSON with a `json.load` / `json.dump` round-trip rather than `openclaw config set`
to preserve the file's structure.

---

## The compaction-floor gotcha (the one that cost real time)

![Compaction-floor mechanism](diagrams/04_compaction_floor_mechanism.png)

OpenClaw reserves `compaction.reserveTokensFloor = 20000` tokens. The usable budget for a turn
is therefore `contextWindow − 20000`. The first attempt used `contextWindow = 32768`, leaving
only ~12k — **less than the system prompt + tool definitions need on their own.** Every fresh
turn instantly overflowed and the compactor errored before the model was ever called:

```
CLI transcript compaction failed for ollama/gemma4:26b-a4b-it-q4_K_M: Already compacted
```

(*"Already compacted"* = there's nothing left to trim but it's still over budget.) Raising the
context to **65536**, then **73728 (72K)** on request, gives ~53k of headroom and fixes it
cleanly while still loading 100% on GPU.

> **Rule:** keep `contextWindow > reserveTokensFloor + system/tool overhead`. Empirically
> ~28k is the floor for this OpenClaw build; 72K was chosen for comfort.

---

## Relation to the Linux ground truth

![Relation to Linux ground truth](diagrams/03_relation_to_linux_groundtruth.png)

Nothing here is hidden state. Every OpenClaw abstraction is a thin wrapper over an OS object
you can inspect directly:

| OpenClaw concept | Linux ground truth | Inspect with |
|---|---|---|
| gateway | systemd unit + loopback socket | `systemctl status openclaw-gateway`, `ss -ltnp` |
| model provider | systemd unit + TCP :11434 | `curl /api/version` |
| loaded model + context | GGUF mmap'd into VRAM, KV cache | `ollama ps`, `nvidia-smi` |
| config | JSON file (atomic `rename()` on write) | `config-audit.jsonl` |
| agent session | JSONL files under `agents/main/sessions/` | `cat *.jsonl` |
| exec tool | unix socket + bearer token → child procs | `exec-approvals.json` |
| capabilities | Ollama Modelfile template + `/api/show` | `ollama show` |

The payoff: when the harness "lies" (Gemma cheerfully claimed to *be* deepseek), the OS objects
don't — `executionTrace`, `ollama ps`, and `nvidia-smi` are authoritative.

---

## Human-operator visibility

![Human-operator visibility](diagrams/08_human_operator_visibility.png)

What you can **confirm directly** (green): the `--json` execution trace, `ollama ps` (loaded
model + context + GPU%), `nvidia-smi` VRAM, `openclaw gateway status`, `openclaw config
get/validate`, `config-audit.jsonl`, the session transcripts, and the exec-approval prompt.

What is **opaque or easy to miss** (amber/red): which session a *bare* `agent` call reuses,
in-memory gateway config drift vs disk, a silent model fallback, compaction firing mid-turn,
tool calls being gated and dropped in non-interactive mode, and the model's own unreliable
self-report. **Operating rule:** trust OS-level ground truth over what the model says, and
after any config change *restart the gateway, then verify with a fresh session.*

---

## Lessons learned

![Lessons learned](diagrams/05_lessons_learned.png)

- The gateway is a **daemon** — config edits need `openclaw gateway restart`.
- **Sessions pin their model at creation** — test new defaults with a fresh `--session-key`.
- `executionTrace.winnerModel` is the **source of truth**, not the model's self-description.
- **Compaction floor vs context** is a hard gate that fails *before* inference.
- **MoE active params ≠ KV-cache cost** — context size drives VRAM.
- A raw `/api/chat` tool test is the cheap **pre-flight** before touching OpenClaw.
- **Native context ≠ usable context** — 262144 won't fit; 72K stays 100% on GPU.

---

## Future directions

![Future directions](diagrams/07_future_directions.png)

Modelfile fork to pin `num_ctx` independent of config · automated `winnerModel` smoke test ·
exploit the unused **vision** capability · tune `--thinking` levels · per-agent model routing ·
map the full VRAM/context ladder · benchmark against `qwen3.5:27b` / `nemotron-cascade-2` ·
wire into Claude Code local-offload hooks.

---

## Repo layout

```
.
├── README.md                       ← you are here (verbose, image-rich)
├── SESSION.md                      ← full chronological session log
├── LICENSE                         ← MIT
├── assets/
│   ├── logo.svg                    ← banner logo (vector)
│   └── logo.png                    ← banner logo (raster fallback)
└── diagrams/
    ├── README.md                   ← diagram index
    ├── 01_system_architecture.{dot,png,svg}
    ├── 02_agent_turn_flow.{dot,png,svg}
    ├── 03_relation_to_linux_groundtruth.{dot,png,svg}
    ├── 04_compaction_floor_mechanism.{dot,png,svg}
    ├── 05_lessons_learned.{dot,png,svg}
    ├── 06_howto.{dot,png,svg}
    ├── 07_future_directions.{dot,png,svg}
    └── 08_human_operator_visibility.{dot,png,svg}
```

Rebuild any diagram: `dot -Tpng NN_name.dot -o NN_name.png && dot -Tsvg NN_name.dot -o NN_name.svg`.

## Rollback

```bash
cp ~/.openclaw/openclaw.json.pre-gemma26b ~/.openclaw/openclaw.json
openclaw gateway restart     # default reverts to the previous model
```

---

*No secrets, tokens, PII, or live config files are included in this repository — only docs and
diagrams about a public model integration. See [`SESSION.md`](./SESSION.md) for the complete log.*

*🤖 Documented with [Claude Code](https://claude.com/claude-code).*
