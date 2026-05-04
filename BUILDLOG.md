# Build Log — open-nano-tool

## Day 0 — 2026-05-03 (Sun)

Setup day. Locked the Artifact 1 scope:

- **Twist:** open-recipe replication of `LiquidAI/LFM2-1.2B-Tool` by post-training `LiquidAI/LFM2.5-1.2B-Instruct` on tool calling.
- **Eval:** BFCL v3 — the public benchmark Liquid did not publish numbers on.
- **SFT data plan:** xLAM / xLAM-2 (Salesforce) primary; ToolACE / Glaive Function Calling v2 as fallback or augmentation.
- **Stack:** PyTorch + transformers + TRL + vLLM + Inspect AI + wandb. Single H100 on RunPod for weeks 1–3.
- **Comparisons:** `LFM2-1.2B-Tool`, `Qwen2.5-1.5B-Instruct`, `SmolLM3-3B`, Claude Haiku 4.5, GPT-4o-mini.

Why this framing won out: Liquid published the checkpoint but not the recipe — that is open territory. Using LFM2.5 (not LFM2) as the base produces the first public 2.5-generation tool-calling specialist, which is a parallel data point rather than a chase of Liquid's number.

What I do not yet know: whether `LFM2.5-1.2B-Base` (the true foundation, not Instruct) is publicly available. If it shows up, swap. If not, stay on Plan B (Instruct).

Next: Week 1 reading queue.
