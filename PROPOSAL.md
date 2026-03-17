  ---
  #proposals — Team ClawDuck

  ---
  Solution Proposal — OfficeQA

  What we found after analyzing the 20 sample tasks:
  OfficeQA is a grounded quantitative reasoning benchmark over the U.S. Treasury Bulletin corpus (697 monthly Markdown files, ~1935–1995). The bottlenecks are not reading comprehension —
  they are:
  1. Knowing which of the 697 files contains the relevant data
  2. Executing precise multi-step calculations correctly (Theil index, HP filter, CAGR, annualized volatility, geometric mean, Euclidean norm, etc.)

  Our approach:
  - Harness: OpenCode
  - Model: DeepSeek-R1 via OpenRouter (strong CoT reasoning, critical for multi-step math)
  - System prompt (prompts/system.j2): corpus navigation strategy, fiscal year conventions, temporal reference resolution (WW2, gold bloc, etc.), Python calculation snippets for every
  formula type seen in the samples
  - Skills: corpus_search.md (grep/loop recipes for the 697-file corpus) + calculations.md (copy-paste Python for Theil, HP filter, Brownian vol, CAGR, Euclidean norm)

  Iteration plan: arena test --n 5 → identify failure class (wrong file / wrong math / wrong rounding) → tighten the prompt/skill → repeat. Reserve submission quota for post-iteration
  runs once the leaderboard opens.

  ---
  Research Proposal

  We want to explore all three directions Oleg mentioned, framed as one unified question:

  ▎ Can the AI engineering loop for OfficeQA be fully automated — no human in the loop?

  Direction 1 — AI Self-Improvement / Evolution
  We plan to use EvoSkill (and compare against GEPA+) to evolve skill prompts using a mini-batch eval loop on the 20 sample tasks. Concrete questions:
  - Which evolution algorithm converges fastest on OfficeQA-style tasks?
  - What is the minimum seed skill quality needed for evolution to produce gains?
  - Can evolution run on auto-eval signal alone (no human labels)?

  Direction 2 — Automated Evaluation
  The evolution loop needs a reward signal. We'll build an auto-eval pipeline:
  - LLM-as-judge with multi-pass self-consistency for open-ended answers
  - Exact match + unit normalization for numerical answers (matching the actual reward.py scoring logic)
  - Synthetic question generation from the Treasury Bulletin corpus itself to expand the eval set beyond 20 samples

  Direction 3 — Transfer / Generalizability
  Once we have a stable skill set for OfficeQA, we'll test zero-shot transfer to TAT-QA and FinQA. Goal: identify which skills are corpus-specific vs. generalizable, and whether a small
  registry of well-written skills can cover multiple grounded reasoning benchmarks.

  ---
  Happy to sync this week — excited to see where this goes!

  ---
