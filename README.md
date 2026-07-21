# CURE-Bench Track 2 — Agentic Tool-Augmented Clinical Reasoning

An agentic, tool-augmented reasoning system built for the **CURE-Bench** competition
(Harvard MIMS Lab) on *drug decision-making in precision therapeutics*. The system
answers clinical drug- and treatment-selection questions by combining an LLM with
**live medical-knowledge tools** and **self-consistency voting**, producing
structured, auditable reasoning for every answer.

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
- **Self-consistency voting** — samples multiple reasoning attempts and majority-votes
  the final choice.
- **Production-grade engineering** — HTTP/response caching, exponential-backoff retries,
  periodic checkpointing, per-run token/cost tracking, and graceful error handling so a
  single failure never breaks a long run.

## Scale & performance

- Ran the full **2,491-question** Phase 2 test set end to end.
- ~**1,092 tokens/question**, ~**$1.11** total inference cost on `gpt-4o-mini`.
- Robust to a ~10-hour run via caching + checkpointing.
- Result / leaderboard placement: _add your final CURE-Bench result here._

## Stack

Python · OpenAI API (`gpt-4o-mini`) · RxNorm & openFDA REST APIs · pandas ·
`tenacity` (retries) · `requests-cache`

## Files

- `curebench_track2_agentic_system.ipynb` — the full pipeline (client, medical toolkit,
  entity extractor, reasoning pipeline, evaluation runner, and submission builder).

## Competition

CURE-Bench: Reasoning Models for Drug Decision-Making in Precision Therapeutics —
Track 2 (Agentic Tool-Augmented Reasoning). https://curebench.ai/
