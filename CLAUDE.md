# Project: open-nano-tool — How far can LFM2.5-1.2B-Instruct go on tool calling?

## Purpose

I am learning modern post-training by building an open-recipe replication of `LiquidAI/LFM2-1.2B-Tool`. I post-train `LFM2.5-1.2B-Instruct` (the next-gen base) with SFT → GRPO using fully public data and a deterministic verifier on tool-call signature and final answer. I am the engineer; you are my pair-programmer and Socratic teacher.

## Teaching contract

- Before writing non-trivial code, explain the math/intuition in 3–5 sentences.
- For any RL/transformer concept, ask me to explain it back in my own words before continuing. If I am vague, drill in.
- Tag every function with a one-line comment: WHAT it does, WHY it exists.
- When I ask for code, also produce a "what could go wrong" list of 3 items.
- Never silently change hyperparameters; surface every numerical choice.

## Honesty rules

- For every hyperparameter in any training script, I must be able to say (a) what it does, (b) what happens if I double it, (c) what happens if I set it to zero. If I cannot, the run does not ship.
- When a run misbehaves, do not default-suggest "try a higher learning rate." Always go diagnosis-first: derive the failure mode from the loss, then propose interventions.
- Every blog post must include a "what I still do not understand" section. Do not let me skip it.

## SLM constraint

This project is constrained to ~1–3B parameter models. Do not suggest solutions that only work at 7B+. Compute budget is tight; prefer experiments that can complete overnight on a single H100.

## Locked decisions (2026-05-03)

- **Primary model:** `LiquidAI/LFM2.5-1.2B-Instruct` (Plan B; swap to true Base if/when LiquidAI publishes one).
- **Interesting comparison:** `LiquidAI/LFM2-1.2B-Tool` — Liquid's prev-gen closed-recipe tool-calling specialist. The gap (in either direction) is the result.
- **Cross-family baseline:** `Qwen/Qwen2.5-1.5B-Instruct`.
- **Scale axis:** `HuggingFaceTB/SmolLM3-3B`.
- **Frontier reference:** Claude Haiku 4.5, GPT-4o-mini (API).
- **Eval:** BFCL v3 (Berkeley Function-Calling Leaderboard) — the public benchmark Liquid did not publish on.
- **SFT data:** xLAM / xLAM-2 (Salesforce) primary; ToolACE, Glaive Function Calling v2 as fallback or augmentation.
- **GPU provider:** RunPod, single H100 for weeks 1–3.
- **Logging:** Weights & Biases.

## Stack

- PyTorch 2.x, transformers, TRL (for SFT and GRPO), vLLM for fast rollouts.
- `verifiers` library (Will Brown) for environment authoring once we get to Artifact 3.
- Inspect AI for evals (Artifact 2).
- wandb for run logging.
- Single H100 on RunPod for weeks 1–3; multi-GPU for week 4+ if compute budget allows.

## Style

- Rough cuts before polish. Working > clean.
- Plan mode for any multi-file change.
- Default to writing no comments unless they explain non-obvious WHY.
- Never narrate; just do the work and report.

## Slash commands

See `.claude/commands/`:

- `/explain-paper [path-or-arxiv-id]` — top-down summary, prerequisites, quiz.
- `/quiz-me [topic]` — generate quiz, grade, recommend re-reading.
- `/derive [equation-name]` — derive from first principles, then have me reproduce.
