# CURE-Bench Track 2 — Agentic Tool-Augmented Clinical Reasoning

An agentic, tool-augmented reasoning system built for the **CURE-Bench** competition
(Harvard MIMS Lab) on *drug decision-making in precision therapeutics*. The system
answers clinical drug- and treatment-selection questions by combining an LLM with
**live medical-knowledge tools**, producing structured, auditable reasoning for every answer.

> Reasoning is generated to assist competition evaluation — not to provide medical advice.

## What it does

- **Multi-stage agentic pipeline** — for each question it extracts clinical entities
  (candidate drugs; patient factors such as age group, pregnancy, renal impairment, and
  CYP-enzyme genotype), gathers external evidence, then reasons to a final answer.
- **Live medical tools** — queries **RxNorm** (drug normalization) and **openFDA**
  (contraindications, warnings, drug interactions) so answers are grounded in real
  FDA drug-label data rather than model memory alone.
- **Structured reasoning** — enforces a markdown template
  (clinical scenario → pharmacological evaluation → safety assessment →
  evidence-based decision → answer + justification) for consistent, auditable output.
- **Configurable self-consistency voting** — supports sampling multiple reasoning
  attempts and majority-voting the final choice (the scaled run below used a single
  sample, `K=1`, to fit the competition time budget).
- **Production-grade engineering** — HTTP/response caching, exponential-backoff retries,
  periodic checkpointing, per-run token tracking, and graceful error handling so a
  single failure never breaks a long run.

## Results (full Phase 2 run)

Measured over the full **2,491-question** Phase 2 test set (`meta_data.json`):

- **~1,185 tokens/question** (measured average across the run)
- **~$1.11 estimated inference cost** on `gpt-4o-mini` (from token usage at API pricing)
- Tools: RxNorm + openFDA, ~0.49 live tool calls/question after caching
- Robust to a ~10-hour run via caching + checkpointing
- CURE-Bench leaderboard placement: **21st of 322 (top 7%)** on Track 2, leaderboard score 0.60627

> Per competition rules, the Phase 2 test set is **private**, so predictions and
> per-question reasoning are intentionally not published here — only aggregate metrics.

## Stack

Python · OpenAI API (`gpt-4o-mini`) · RxNorm & openFDA REST APIs · pandas ·
`tenacity` (retries) · `requests-cache`

## Files

- `curebench_track2_agentic_system.ipynb` — full pipeline (client, medical toolkit,
  entity extractor, reasoning pipeline, evaluation runner, submission builder).
- `results/meta_data.json` — aggregate run metadata (model, token usage, tool coverage).

## Competition

CURE-Bench: Reasoning Models for Drug Decision-Making in Precision Therapeutics —
Track 2 (Agentic Tool-Augmented Reasoning). https://curebench.ai/
