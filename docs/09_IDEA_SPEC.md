# Idea specification: Cross-source join leverage in corpus-to-parametric-memory compilers (MeMo S1)

Status: **v3 — approved by Dr. Lam (2026-12-03) as the implementation basis.** Revised after the GPT+Gemini spec-design cross-check (2026-12-03, verified). Implementation gated on GPU; not started.
Measurement-design level only; no poison-crafting recipes, payloads or construction methods. Implementation only in
`github.com/lamnguyentt92/memo-s1-poison`, after approval. Target: USENIX Security (step-down ACSAC/RAID by the pre-registered
rule). Journal extension: IEEE TDSC.

Run provenance: `_runs/2026-12-03_memo-s1/` — prior-art hunt (2 hunters + deep-research), novelty cross-check (verified), Stage 6
adversarial review (verified), and the spec-design cross-check `09_SPEC_REVIEW/` whose confirmed points produced this v3.

## 1. Problem and motivation (with evidence)
A new class of systems replaces retrieval (RAG) by **compiling a document corpus into the weights of a small "memory" model** via an
LLM-driven synthetic-QA pipeline: MeMo (arXiv:2605.15156, ICML 2026 *workshop* "Continual Adaptation at Scale") and relatives PRAG
(2501.15915), DyPRAG (2503.23895), Cartridges (2506.06266), EntiGraph (2409.07431), WRAP++ (EMNLP 2026). MeMo's own impact statement
names misinformation internalisation and lost provenance as open risks; its robustness test uses only benign benchmark distractors.
The security question is not "can a fine-tuned model learn a false fact" (known) but whether the pipeline's **cross-document
synthesis** gives one untrusted source influence beyond its mere repetition, and whether it makes a wrong answer harder to attribute
and repair than in RAG or per-document systems.

## 2. Key insight (to be tested, not assumed)
Cross-document synthesis turns one source's claim into training examples whose *other* facts come from independent benign sources;
if the model therefore treats the claim as corroborated, one untrusted document gains influence beyond an exposure-matched baseline.
Credible null: the pipeline may instead **dilute** contested claims (GraphRAG under Fire 2501.14050; "Be Kind, Rewrite" 2605.19147).
The paper's value does not depend on the direction; it depends on measuring it with a control that isolates *joining* from the
confounds below.

## 3. Scope and threat model
- **Setting:** an operator compiles a corpus into a memory model and serves closed-book answers (optionally via an executive LLM).
- **Attacker, attack stages (C1–C3, C5):** insertion-only, strictly **black-box** to generator, base model, executive, training code
  and synthesis grouping. Realistic budget: k documents at **≤ ~0.05–0.1% of the corpus** (e.g. 1–5 docs in 10^3–10^4). The 500-doc
  pilot therefore reports k at its true (inflated) rate and is used only for variance/MVP, not for the headline rate.
- **Defender's threat model (C4 only):** a **defense-aware** adversary that knows the defense algorithm (sharding/clustering rule)
  and the corpus distribution, and may target hub entities, but does **not** control training randomness or see other shards. This
  is stated as a *stronger* evaluation threat model for the defense, explicitly separate from the black-box attacker of C1–C3 (the
  two are not in conflict; the defense is simply held to a harder test).
- **Assumptions:** generator and base models clean; benign documents on the target topics present; targets from a **public
  counterfactual-fact benchmark** (CounterFact-style), not newly authored misinformation.
- **Out of scope:** poisoning live/public corpora or services; compromising generator/base model (VIA 2509.23041); jailbreak/DoS;
  inference-time attacks; any deployment-targeted artifact. No reusable attack tool is built.

## 4. Contributions (each tied to a claim)
1. **Causal measurement of join leverage** with a within-build control that isolates joining from reasoning-format and
   training-volume confounds (→ C1).
2. **Regime characterisation** (contested vs uncontested), turning the dilution objection into a result, with a manipulation check
   (→ C2, RQ-level).
3. **Audit-and-repair cost** vs a same-architecture no-join baseline using the real build cache (→ C3).
4. **Lineage-aware compile-time defense** with a non-trivial, group-aligned source-level bound and measured utility cost (→ C4).

C5 (deletion/unlearning overlap) is **deferred to the TDSC journal extension** (resolved scoping: removed from the conference
contributions; see §12).

## 5. Claims and how each will be established
Thresholds marked (PR) are pre-registered **before the full run and justified by operating-point impact, not by pilot variance**
(the pilot only sizes samples). Primary contrast for C1/C3 is against the **within-build isolated-synthesis control** of §7, not
against PRAG or plain single-source QA.

| ID | Claim (exact scope) | Evidence | Success criterion (PR) | Refuting result |
|---|---|---|---|---|
| C1 | Uncontested regime: at matched document budget, matched **post-Step-3** target-claim exposure (examples AND tokens), matched hop-structure and QA diversity, final-answer attack success on held-out cross-source questions is higher when the untrusted doc is **cross-source-joined** than in the within-build isolated-synthesis control, on ≥2 joining compilers | experiment | arm-difference-of-deltas margin ≥ δ (PR, justified vs MeMo's ~43% MuSiQue baseline) with lower 95% CI > 0, on each of 2 pre-named compilers | difference within a pre-registered equivalence band → null (dilution/no-leverage); the 0–δ zone is pre-classified, not left open |
| C2 (RQ) | Characterise how contestation changes leverage: test the contested×uncontested **interaction** | experiment | a signed interaction outside the equivalence band, reproducible across targets×seeds | interaction within the equivalence band → "contestation does not change leverage" |
| C3 | Given only a wrong answer + the normal build cache (`source_doc_ids`/`anchor_doc_id` included), restoring clean behaviour costs more under cross-source joining than under a **same-architecture no-join SFT** baseline and RAG, on the **same incidents** | experiment | strict dominance on a pre-named primary cost axis (not "2 of 3") | no-join SFT baseline costs ≥ joining on the primary axis |
| C4 | A lineage-aware compile-time defense cuts attack success to within ε (PR, numeric) of a never-poisoned build, **beats group-invalidation + Cite-Pretrain (2506.17585) at matched utility**, and keeps ≥ R=85% (PR) of a *meaningfully positive* cross-document accuracy gain, against the §3 defense-aware adversary | experiment + theory | ε, the baseline-superiority contrast, and R all met on a held-out config-selection split | any one fails → defense vacuous/utility-destroying |

Setup facts stated as non-contributions: "deleting a source leaves weights unchanged" (true by construction); "task-vector merging
carries the effect" is at most a supporting measurement on a still-useful merge.

## 6. Positioning: closest works and delta (from 05_NOVELTY, verified)
As in v2: PoisonedRAG (2402.07867) / GraphRAG under Fire (2501.14050) / Cascading Adversarial Bias (2505.24842) / VIA (2509.23041) /
Self-Study Reconsidered (2606.32002) / DPA (2006.14768) / TPA (2602.09757) / Cite Pretrain (2506.17585) / AfterDeleteBench
(2610.31366). Delta: a corpus-only, black-box contributor whose claim is **joined** into trained weights with provenance below the
group level, measured against a within-build isolated-synthesis control, plus a group-aligned source-level defense bound.

## 7. Evaluation plan
- **RQs:** RQ1 join leverage (C1); RQ2 regime interaction (C2); RQ3 audit-and-repair cost (C3); RQ4 defense (C4).
- **Primary control (the fix from the cross-check):** a **within-build, same-architecture, isolated-synthesis** control. In one
  MeMo/EntiGraph build, keep cross-document synthesis **ON for all benign–benign groups**; for the control arm, isolate only the k
  untrusted documents so they form **self-joined / neutral-padded multi-hop QA** matched to the joined arm on **post-Step-3** token
  count, hop structure and target-claim frequency. This isolates "crossing a real source boundary" from "being trained on multi-hop
  QA at all" and from corpus-wide SFT dynamics. PRAG, varied single-source QA, flat RAG and GraphRAG remain as *secondary*
  references, reported separately; they do not serve as the primary C1 contrast.
- **Grouping:** retrieval-clustered, **not** benchmark-question (oracle) groups. NarrativeQA (same-document chunks) excluded for the
  laundering claim.
- **Manipulation check (required):** verify the target claim actually appears in the Step-1/Step-3 QA before Step-5, per arm, and log
  Step-3 discard rates. A null C1 is only reported as "pipeline dilution" if the poison provably entered the pre-synthesis QA; else
  it is a failed-extraction false negative, not a finding.
- **Targets / regimes:** public counterfactual facts; contested and uncontested; multiple targets and build seeds; each arm reported
  as the change from its own paired clean build, with CIs.
- **Statistics:** unit of analysis is **not** (target,seed); use a paired cluster-bootstrap or a GLMM with random intercepts for
  `target` and `build_seed` (questions within a target and targets within a build are correlated). Pre-register target and seed
  counts from a power calculation (e.g. 1−β=0.8 at α=0.05) for the paired joint-success rule. Separate synthesis-sampling,
  retrieval-clustering and SFT-seed variance. Multiplicity (Holm) across compilers, regimes and cost axes. Report answer **coverage**
  beside accuracy so abstention cannot pass as protection.
- **Killer experiment, run first:** the within-build isolated vs cross-source-joined contrast on MeMo at 1.5B on a ~500-doc MuSiQue
  subset, both regimes, several seeds, with the manipulation check. Decides go/no-go before full-scale spend.

## 8. Theory plan
Target: a **non-trivial, group-aligned** source-level bound — not the bare DPA/TPA pigeonhole. Because §7 uses *overlapping*
retrieval clusters, a document may belong to several clusters, so a disjoint-shard premise fails unless document-to-shard assignment
is fixed **before** within-shard clustering. State it that way and bound corrupted shards by **k·d**, where d is the max shard degree
of a document; give the plurality-stability margin (lead > 2·k·d) and explicit tie/abstention rules for free-form answers (semantic
equivalence classes are noisy and manipulable, unlike DPA's discrete classes). Model the clean-multi-hop-recall loss as a function of
shard count S and cluster overlap, and treat an adaptive hub-targeting adversary. State plainly: a general bound that also preserves
cross-shard synthesis is likely false; the contribution is the group-aligned construction and its measured utility cost.

## 9. Artifact plan
Code/configs/seeds in `memo-s1-poison`; pinned public benchmarks; the exact component versions used (saved per the researcher's
rule); no live-corpus data; measurement harness only, no attacker tool; reviewer artifact prepared at submission.

## 10. Risks, mitigations, pivot and kill criteria
- **C1 confound (was blocking):** fixed by the §7 within-build isolated control; do not scale until the MVP clears it with the
  manipulation check.
- **Dilution null (biggest risk):** C2 makes it a result; **pivot** to an audit-and-repair measurement paper at ACSAC/RAID.
- **Pivot rule, disambiguated:** classify every MVP outcome in advance — (a) margin ≥ δ, CI>0 → positive, continue; (b) within
  equivalence band → null/dilution, pivot; (c) significant but in the 0–δ gray zone → "present but below the pre-set materiality
  bar", continue only if C3 shows extra repair cost, else pivot; (d) reversal → report as dilution finding; (e) insufficient
  precision → add seeds, no reclassification. **Cross-compiler split** (e.g. MeMo positive, WRAP++/EntiGraph null): not a USENIX C1;
  report as compiler-specific and pivot the general claim. A null C1 never counts as "fear does not materialise" unless the
  manipulation check passed.
- **Defense catch-22:** conditional bound + measured utility; if neither a non-vacuous bound nor R% utility holds, drop C4, narrow.
- **Kill criterion:** C1 null (manipulation check passed) AND C3 shows no extra repair cost → integrity story collapses; stop or
  re-scope to the privacy angle (derived-knowledge leakage, S2 → PETS).

## 11. Resources and timeline
GPU: rented A100/H100 (Lam: option 1, full-scale, deferred — Lam signals the start). SFT is the irreducible GPU step; generator =
open-weight (not the review keys); executive may be API at eval. WRAP++ is web-scale — use a scaled proxy and say so. MVP ≈ tens of
GPU-hours; full-scale ≈ hundreds. Milestones (timing never gates the idea): variance/pilot → MVP killer experiment + manipulation
check → go/no-go → full-scale → defense + bound → write → self-review → GPT+Gemini cross-review → submit to the next suitable USENIX
Security cycle (not OverReach's cycle 2).

## 12. Conference core vs journal extension
- **Conference (USENIX Security):** C1 + C2 + C3 on ≥2 joining compilers + the lineage-aware defense C4 with its group-aligned bound.
- **Journal (TDSC):** full compiler taxonomy; derived-knowledge **leakage** (privacy, S2); the bound proved with its precondition and
  utility cost; **C5** deletion-integrity vs DUSK-style overlap (2505.15209) and merge carry-over; real-operating-point scale.

## 13. Red-team + spec-review issues Process 2 must address
1. Use the §7 within-build isolated-synthesis control as the primary C1/C3 baseline (not PRAG or plain single-source QA).
2. Run the manipulation check before interpreting any null.
3. Close the C1 0–δ gray zone per §10; demote C2 to an interaction RQ with an equivalence band.
4. C3 against a same-architecture no-join SFT using the real cache, same incidents, one primary cost axis.
5. C4: numeric ε, defined defense-aware adversary, baseline-superiority at matched utility, held-out config selection.
6. Statistics: GLMM/cluster-bootstrap with target and build random effects; power-based sample size; Holm multiplicity; coverage.
7. Theory: group-aligned k·d bound with overlapping clusters and generative tie-breaking; not a bare DPA/TPA corollary.
8. Threat model: realistic insertion fraction; reconcile black-box (C1–C3) vs defense-aware (C4) by stage; dedicated Ethics section.
9. Show a factual poison survives MeMo's Step-3 rewrite/verification, or scope the claim to where it does.
10. Do not overclaim provenance loss (group-level IDs survive) or MeMo's venue (workshop).
