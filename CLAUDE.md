# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## CRITICAL: AgentRail Session Protocol (MUST follow exactly)

This project uses AgentRail. Every session follows this exact sequence:

### 1. START (do this FIRST, before anything else)
```bash
agentrail next
```
Read the output carefully. It tells you your current step, prompt, skill docs, and past trajectories.

### 2. BEGIN (immediately after reading the next output)
```bash
agentrail begin
```

### 3. WORK (do what the step prompt says)
Do NOT ask the user "want me to proceed?" or "shall I start?". The step prompt IS your instruction. Execute it.

### 4. COMMIT (after the work is done)
Commit your code changes with git.

### 5. COMPLETE (LAST thing, after committing)
```bash
agentrail complete --summary "what you accomplished" \
  --reward 1 \
  --actions "tools and approach used"
```
If the step failed: `--reward -1 --failure-mode "what went wrong"`
If the saga is finished: add `--done`

### 6. STOP (after complete, DO NOT continue working)
Do NOT make any further code changes after running agentrail complete.
Any changes after complete are untracked and invisible to the next session.
If you see more work to do, it belongs in the NEXT step, not this session.

Do NOT skip any of these steps. The next session depends on your trajectory recording.

## Project

Neural Thickets in Rust (nt-rs): demonstrate that nearby model parameter
perturbations produce task-specific specialists, and that top-K selection
plus ensembling beats baseline inference.

Based on the RandOpt approach from: https://www.alphaxiv.org/overview/2603.12228.pdfv1

Key idea: in large pretrained models, the weight-space neighborhood is dense
with "good" solutions specialized for different tasks. Instead of fine-tuning
(gradient search), sample random perturbations, evaluate, select top-K, and
ensemble. This is embarrassingly parallel.

## Architecture

Rust workspace with crates:
- `thicket-cli` -- CLI binary
- `thicket-core` -- variant generation, selection, ensemble logic
- `thicket-eval` -- benchmark harness, scoring, reporting
- `thicket-backends` -- model backends (llama.cpp, MLX, HTTP)
- `thicket-report` -- result aggregation, plots, tables

## Available Task Types

`rust-project-init`, `rust-clippy-fix`, `rust-test-write`, `pre-commit`

## Build

```bash
cargo build
cargo test
cargo clippy -- -D warnings
```

Edition 2024. Never suppress warnings.

## Key Reference

Read `docs/research.txt` for the full design research and saga breakdown.
Read `docs/papers.txt` for the source paper link.
