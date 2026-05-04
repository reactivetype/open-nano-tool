# Roadmap — open-nano-tool

Updated 2026-05-03.

## Artifact 1: How far can LFM2.5-1.2B-Instruct go on tool calling?

### Month 1 (May 2026) — Map the territory + first reproduction

- [ ] **Week 1** — Read DeepSeek-R1, Tülu 3, LFM2 Tech Report, Liquid Nanos blog, LFM2-350M-Math RL post. Post 500-word "what I think modern post-training is" build-log.
- [ ] **Week 2** — Get Phil Schmid's mini-deepseek-r1 (Countdown) running on a rented H100. Just reproduce.
- [ ] **Week 3** — Replace Countdown with a tool-calling toy task (3 tools, hand-built). First wandb run on `LFM2.5-1.2B-Instruct`.

### Month 2 (June 2026) — Stand on the reproduction

- [ ] **Week 4** — SFT warmup pipeline on xLAM / xLAM-2 subset.
- [ ] **Week 5** — GRPO loop with deterministic verifier (call signature + final answer).
- [ ] **Week 6** — First end-to-end run: SFT → GRPO on `LFM2.5-1.2B-Instruct`. Baseline numbers on a small held-out tool-calling eval.

### Month 3 (July 2026) — Comparison + first results

- [ ] **Week 7** — Run BFCL v3 on `LFM2.5-1.2B-Instruct` (post-trained), `LFM2-1.2B-Tool`, `Qwen2.5-1.5B-Instruct`.
- [ ] **Week 8** — Multi-model run on `SmolLM3-3B` with same recipe.
- [ ] **Week 9** — Frontier reference numbers (Claude Haiku 4.5, GPT-4o-mini) via API.
- [ ] **Week 10** — Begin Artifact 2 (eval design) while results compile.

### Month 4 (August 2026) — Ablations + writeup

- [ ] **Week 11–12** — Ablations on top 3 design choices (data mix, GRPO group size, KL coefficient).
- [ ] **Week 13** — Public model card + GGUF export.
- [ ] **Week 14** — 2,500-word blog post: recipe → results → ablations → what surprised me → what I would do with 10× compute.
- [ ] **Week 15** — Public launch: HF model card, blog post, X thread.

## Public commitments

| Date | Commitment |
|---|---|
| 2026-05-04 (Mon) | Week 1 deliverables list posted on X |
| 2026-05-08 (Fri) | First Ship-Something-Friday post |
| 2026-05-11 (Sun) | First weekly review + buddy DM |
| 2026-05-?? | First wandb run public link |
| 2026-08-?? | Artifact 1 launch (target: end of August 2026) |

Slipping these by a couple of weeks is fine. Slipping them silently is not. If a date slips, it gets renamed and a "what slipped and why" line goes in `BUILDLOG.md`.
