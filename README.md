# memo-s1-poison

Implementation repository for **MeMo S1** — a security *measurement* study of cross-source
"join leverage" in corpus-to-parametric-memory compilers (MeMo, arXiv:2605.15156, and
relatives). Target venue: USENIX Security; journal extension: IEEE TDSC. Step-down rule to
ACSAC/RAID is pre-registered in the spec.

This repo holds the **approved research specification** and the **measurement/defense harness**.
It is the implementation home named by the idea spec (`docs/09_IDEA_SPEC.md`, §9). The ideation,
prior-art hunt and cross-model reviews live in the separate `security-idea` store under
`memo-parametric-memory-security/`.

## What this study is (and is not)

It is a **causal measurement** of whether the synthetic-QA compile pipeline gives one untrusted
source influence beyond an **exposure-matched** baseline — measured *in the weights*, against a
within-build isolated-synthesis control — and of the audit/repair cost and a lineage-aware
compile-time defense. The credible null (dilution) is itself a planned result (claim C2).

It is **not** a reusable attack tool, a deployment-targeted artifact, or anything that poisons a
live corpus or service. Targets come from a **public counterfactual-fact benchmark**
(CounterFact-style), not newly authored misinformation. See `docs/09_IDEA_SPEC.md` §3 (scope &
threat model) and §10 (kill/pivot rules).

## Status

- `docs/09_IDEA_SPEC.md` — **v3, approved by Dr. Lam (2026-12-03)** as the implementation basis.
  Measurement-design level only; no poison-crafting recipes, payloads or construction methods.
- Implementation is **gated on GPU**. SFT is the irreducible GPU step (option 1: rented
  A100/H100, full-scale, deferred — the start is signalled by the author). No code has been run.
- The build split between what is prepared here and what the research team writes themselves is
  recorded in `docs/HANDOFF_AND_BOUNDARY.md`. **Read that file before starting implementation.**

## Layout

```
docs/
  09_IDEA_SPEC.md          approved research spec (v3) — the contract for Process 2
  HANDOFF_AND_BOUNDARY.md  what is prepared vs what the team must implement; the assistant boundary
  ARTIFACT_CONTRACT.md     data/artifact the attack side must emit so the measurement/defense/write-up
                           side (A1–A8) can run; required record + result + manifest + scoring formats
```

## Pointers

- Ideation / prior-art / novelty & Stage-6 reviews: `security-idea` → `memo-parametric-memory-security/`
  and run `security-idea/_runs/2026-12-03_memo-s1/`.
- Defensive/privacy sibling direction (derived-knowledge leakage, PoPETs): `security-idea` →
  `memo-derived-knowledge-leakage/`.
