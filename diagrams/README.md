# Diagrams — gemma4:26b-a4b-it-q4_K_M → OpenClaw

Verbose Graphviz diagram set explaining the integration from multiple angles. Each diagram
has a `.dot` source plus rendered `.png` (raster) and `.svg` (vector). GitHub-dark theme,
color-coded: blue=entry/actor, green=good/confirmed, amber=caution, red=failure,
purple=insight/meta.

Rebuild any diagram:
```bash
dot -Tpng NN_name.dot -o NN_name.png
dot -Tsvg NN_name.dot -o NN_name.svg
```

| # | Diagram | What it explains |
|---|---------|------------------|
| 01 | [System Architecture](01_system_architecture.png) ([svg](01_system_architecture.svg)) | Full stack: operator → CLI → gateway daemon → Ollama → gemma MoE on dual GPUs; config, sessions, exec-approvals, tool layer. The in-memory-config restart caveat. |
| 02 | [Agent Turn Flow](02_agent_turn_flow.png) ([svg](02_agent_turn_flow.svg)) | Lifecycle of one `openclaw agent` turn: session resolve (new vs pinned) → compaction gate → Ollama `/api/chat` → tool loop → `executionTrace.winnerModel`. |
| 03 | [Relation to Linux Ground Truth](03_relation_to_linux_groundtruth.png) ([svg](03_relation_to_linux_groundtruth.svg)) | Every OpenClaw abstraction (gateway, model, config, session, exec, capabilities) mapped to a verifiable OS object (systemd unit, socket, GGUF/VRAM, JSON file, JSONL). |
| 04 | [Compaction-Floor Mechanism](04_compaction_floor_mechanism.png) ([svg](04_compaction_floor_mechanism.svg)) | The core gotcha as token-budget math: `contextWindow - reserveTokensFloor(20000)`. 32768 → `Already compacted` error; 73728 (72K) → works. |
| 05 | [Lessons Learned](05_lessons_learned.png) ([svg](05_lessons_learned.svg)) | Daemon restart, session model-pinning, winnerModel as source of truth, compaction floor, MoE KV-cache reality, pre-flight tool test, native≠usable context. |
| 06 | [How-To Runbook](06_howto.png) ([svg](06_howto.svg)) | Reproducible flow to register any Ollama model as the OpenClaw default: pre-flight → backup → add entry → set primary → validate → restart → verify → rollback. |
| 07 | [Future Directions](07_future_directions.png) ([svg](07_future_directions.svg)) | Modelfile fork, smoke-test automation, vision/thinking tuning, per-agent routing, VRAM/ctx ladder, benchmark vs alternatives, hook integration. |
| 08 | [Human-Operator Visibility](08_human_operator_visibility.png) ([svg](08_human_operator_visibility.svg)) | What an operator can directly confirm (executionTrace, `ollama ps`, `nvidia-smi`, gateway status, audit log, transcripts) vs opaque/inferred state (session reuse, config drift, silent fallback, mid-turn compaction, model self-report). |

See [`../SESSION.md`](../SESSION.md) for the full narrative and [`../README.md`](../README.md) for the runbook.
