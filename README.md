# open-nano-tool

**Open-recipe replication of `LiquidAI/LFM2-1.2B-Tool`.**

Liquid AI released a 1.2B-parameter tool-calling specialist as part of their LFM2 Nanos but did not publish the training recipe. This project asks: *can a fully-public SFT → GRPO pipeline, applied to the next-generation `LFM2.5-1.2B-Instruct` base, match a closed-recipe specialist on tool-calling?*

## Why this matters

- **For the author:** An honest inquiry into modern post-training — reproducing a known specialist from public ingredients to see where data, algorithm, and base-model choices actually matter, and where they do not. The questions worth asking only surface in the doing.
- **For the field:** Tool calling is a foundational primitive for agentic systems. Most public post-training work either uses 7B+ models or treats tool calling as a sub-task. This project produces an open recipe and a clean comparison data point at the 1B-class scale.
- **For Liquid:** A friendly outside replication. If the open recipe matches the closed one, the answer is "modern open data is enough." If it falls short, the gap quantifies the value of Liquid's proprietary tool-calling data.

## Models

| Slot | Model | Role |
|---|---|---|
| Primary (trained) | `LiquidAI/LFM2.5-1.2B-Instruct` | The base for post-training. |
| Interesting comparison | `LiquidAI/LFM2-1.2B-Tool` | Liquid's prev-gen closed-recipe specialist. |
| Cross-family baseline | `Qwen/Qwen2.5-1.5B-Instruct` | Best non-Liquid tool-caller at this scale. |
| Scale-axis comparison | `HuggingFaceTB/SmolLM3-3B` | "What does 2.5× params buy?" |
| Frontier reference | Claude Haiku 4.5, GPT-4o-mini | "100× larger" upper bound (API). |

## Recipe (planned, not yet implemented)

1. **SFT warmup** on a curated tool-calling dataset (xLAM / xLAM-2 baseline; possibly extended with synthetic + distilled traces from a frontier model).
2. **GRPO / RLVR** with a deterministic verifier on tool-call signature and final answer.
3. **Eval** on BFCL v3 (Berkeley Function-Calling Leaderboard).

## Status

🟡 Week 0 — repo scaffolded, decisions locked, training scripts not yet written.

See [`BUILDLOG.md`](./BUILDLOG.md) for daily updates and [`ROADMAP.md`](./ROADMAP.md) for milestone targets.

## Constraints

- **Compute:** Single H100 on RunPod for weeks 1–3; multi-GPU for week 4+ if budget allows. SLM training is cheap by design — a GRPO ablation on a 1B model finishes overnight.
- **Scale:** ~1–3B parameter models only. Recipes that require 7B+ are out of scope.
- **Data:** Public datasets only (xLAM / xLAM-2, ToolACE, Glaive Function Calling v2). No proprietary scraping.

## License

- **Code in this repository:** MIT.
- **Trained-model checkpoints (when released):** **LFM Open License v1.0** (inherited from the `LFM2.5-1.2B-Instruct` base). Notably, the LFM Open License limits commercial use by entities with **≥$10M annual revenue**; research, personal, and small-business commercial use are permitted. See [Liquid's LFM Open License v1.0](https://huggingface.co/LiquidAI/LFM2.5-1.2B-Instruct/blob/main/LICENSE); a NOTICE file will accompany any released checkpoint.
- **Comparison models** (`LFM2-1.2B-Tool`, `Qwen2.5-1.5B-Instruct`, `SmolLM3-3B`) are used only for evaluation — not redistributed — so their licenses do not bind this repo.
- **Training-data licensing** (xLAM / xLAM-2, etc.) will be reviewed at SFT time (Week 2). If a chosen dataset's terms conflict with checkpoint redistribution, the writeup will document the constraint and an alternative selected.
