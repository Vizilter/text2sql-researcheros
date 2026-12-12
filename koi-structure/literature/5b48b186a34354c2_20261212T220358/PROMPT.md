Use the skill `literature-cluster-orchestrator` (.cursor/skills/literature-cluster-orchestrator/SKILL.md).

Run the full multi-agent protocol (partition → worker findings → cross-judgments → orchestrator clusters + Related Work) for this staged literature job.

## Research question
Which methods improve text-to-SQL accuracy when all questions refer to the same database?

## Staged inputs (already selected by the user)
- Papers JSON: `koi-structure/literature/5b48b186a34354c2_20261212T220358/input.json`
- Output directory: `koi-structure/literature/5b48b186a34354c2_20261212T220358/`
- run_id: `5b48b186a34354c2_20261212T220358`
- query_hash: `5b48b186a34354c2` (question fingerprint only — not the directory name)

## Selected papers (3)
1. Text-to-SQL in the Wild: A Naturally-Occurring Dataset Based on Stack Exchange Data
   2021 · Moshe Hazoom, Vibhor Malik, Ben Bogin
   https://doi.org/10.18653/v1/2021.nlp4prog-1.9
2. PromptMind Team at EHRSQL-2024: Improving Reliability of SQL Generation using Ensemble LLMs
   2024 · Satya Gundabathula, Sriram Kolar
   https://doi.org/10.18653/v1/2024.clinicalnlp-1.34
3. BookSQL: A Large Scale Text-to-SQL Dataset for Accounting Domain
   2024 · Rahul Kumar, Amar Raja Dibbu, Shrutendra Harsola, Vignesh Subrahmaniam, Ashutosh Modi
   https://doi.org/10.18653/v1/2024.naacl-long.28

## Required outputs (write under the output directory)
Follow the skill storage contract exactly:
- `input.json` is already written — read papers + abstracts from it (fetch PDF/HTML text when useful)
- `workers/wXX_findings.json`, `workers/wXX_judgments.json`
- `findings.json`, `similarity.json`
- `related_work.draft.md`, then critic→revise → `related_work.md`, `rw_critique.json`, `report.md`
- In `report.md` / cluster UI: each paper under a cluster must show **TLDR**, **answer to the question**, and **quotes** (from findings)
- `index.json` (machine-readable manifest for the UI; include both `run_id` and `query_hash`)
- Upsert this run into `../index.json` keyed by **`run_id` only** (never replace other history rows that share the same question / query_hash)

Do not invent paper titles. Every selected paper must land in a primary cluster.
Related Work must be continuous survey prose with contrast across groups
(`[1, 2, 3]` vs `[4, 5]`), never one paragraph/heading per cluster.
After the draft Related Work, run the RW Critic (does it answer the research question?)
and revise from the comments (up to 2 rounds) before finalizing `report.md`.
When finished, leave `report.md` ready for the Literature page to poll and render.
