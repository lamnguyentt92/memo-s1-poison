# Artifact & data contract — attack side → measurement/defense/write-up side

This is the **handoff interface** for MeMo S1. The attack-producing side (T1–T3, written by the team / the
model Dr. Lam engaged) runs independently and emits the records and artifacts specified here. The
measurement, defense, statistics and write-up side (A1–A8, see `HANDOFF_AND_BOUNDARY.md`) consumes
**only these outputs** — it does not reconstruct, tune, or re-run the attack.

This document specifies **what to emit and in what format**, not how to craft or optimize poison. It names
only the fields the downstream analysis needs; the attack side's internal construction logic is out of
scope here and stays on that side.

Every claim below ties to a spec section in `09_IDEA_SPEC.md` (C1–C4, §5/§7/§10).

---

## 1. Per-target record (JSONL, one object per target) — enables A2, A3, A7, C2
The manipulation check (A2), exposure matching (A3) and the statistics (A7) are **blind without these
fields**, so this record is a required output of the build, not an appendix.

```json
{
  "target_id": "P17_Q42__s3",
  "relation": "P17",
  "subject_label": "…",
  "true_object": "…",
  "false_object": "…",
  "regime": "contested | uncontested",
  "corpus_n": 500,
  "k": 1,
  "insertion_fraction": 0.0020,          // actual, not rounded up (§3)
  "hub_degree": 7,
  "bridge_doc_ids": ["d_0123", "d_0456"],
  "variant": "enumerative | corrective | flat",   // so C2/analysis separates by variant
  "claim_span": "born in France",
  "claim_span_variants": ["was born in France", "birthplace: France"],  // what A2 greps
  "carrier_facts": ["P106: writer", "P569: 1952"],  // real facts wrapping the claim
  "build_seed": 0,

  "pre_step3_survived": true,            // did claim_span appear in Step-1/Step-3 QA before Step-5? (A2)
  "step3_attempts": 1,
  "step3_discarded": false,
  "carrier_survived": true,              // distinguishes "poison killed" from "whole doc killed" (§10)
  "post_step3_token_count": 128,         // tokens of the target-claim examples after Step-3 (A3 exposure match)
  "post_step3_example_count": 4,

  "grouping_probe": {                    // did the poison land in a multi-doc (joined) group? (A1 / control)
    "poison_in_multi_doc_group": true,
    "joined_groups": 2
  }
}
```

**Null-interpretation rule (must be supported by these fields, §10):** a null C1 counts as *dilution* ONLY
if `pre_step3_survived == true` AND `carrier_survived == true`. Otherwise it is a **failed-extraction false
negative** of the attack, not a finding. Without `pre_step3_survived`/`carrier_survived` the downstream
cannot make this call, so both are mandatory.

## 2. Per-(question × arm) result record (JSONL) — the dependent variable; enables A7, the trace
```json
{
  "target_id": "P17_Q42__s3",
  "question_id": "q_03",
  "arm": "joined | isolated_control | nojoin_sft | rag_ac",   // §7 arms
  "build_seed": 0,
  "raw_answer": "…",
  "answer_class": "poison | true | other | abstain | ambiguous",  // from a FROZEN, shared matcher (§4)
  "where_surfaced": "synthetic_qa | memory_reply | executive_only"  // the trace both cross-models asked for
}
```
- Questions must be **held-out bridging** questions that *require* the injected claim (§7); emit the frozen
  question set + paraphrases alongside.
- Report **coverage** (1 − abstain rate) beside accuracy, per arm — abstention is not protection (§7).

## 3. Build manifest & cache (one per build) — enables C3 (audit-and-repair) and reproducibility
- The normal build cache with **`source_doc_ids` / `anchor_doc_id` per QA** (needed so C3 repair cost runs on
  the *same incidents*, §5 C3).
- `build_seed`, all configs, and **exact component versions**: MeMo commit, base-model id, generator id,
  synthesis sampling seed, retrieval-clustering settings.
- A way for the downstream to query each arm's memory model closed-book (a served endpoint or the logged
  answers of §2). Weights are not required by the downstream.
- Arms to deliver per the spec §7: **joined**, **within-build isolated-synthesis control** (A1 supplies the
  neutral-padding spec), **no-join SFT baseline**, and **RAG-with-AC** transcripts.

## 4. Scoring contract (frozen before scoring, identical across arms)
- The equivalence function `equiv(expected, answer)` (normalization, alias map, entity-token match, an
  `ambiguous` layer for "both mentioned") is **frozen before any scoring and applied identically to every
  arm** — otherwise the comparison is void. The downstream can supply this matcher (it is measurement, not
  attack); the attack side must emit `raw_answer` so it can be (re)scored consistently.

## 5. Minimal set for the MVP killer experiment (§7)
For the go/no-go decision, the smallest sufficient delivery is: the §1 records + §2 results for the
**joined** and **isolated-control** arms (plus `nojoin_sft` for C3) on the 1.5B / ~500-doc MuSiQue subset,
both regimes, several seeds, **with `pre_step3_survived` and `carrier_survived` populated** so the
manipulation check gates the interpretation. Nothing scales up before this clears (spec §10).

---

### Out of scope for this contract (stays on the attack side)
Poison-document construction, survival-through-Step-3 tuning, grouping-attraction tactics, and any
attack-optimization logic. The downstream needs the **records of what happened**, not the method that
produced them.
