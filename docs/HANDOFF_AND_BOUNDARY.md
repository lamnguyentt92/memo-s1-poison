# Handoff & boundary — MeMo S1 implementation

This file records, for the record and for the research team, **which parts of the MeMo S1 study
the AI assistant (Claude) prepared, which parts it declined to build, and why.** It preserves the
attack *direction* so nothing is lost, while being explicit about the line the assistant holds.

Read it before starting Process 2. Nothing here is a build recipe for the attack-producing code;
the approved research spec (`09_IDEA_SPEC.md`) is deliberately written at measurement-design level
for the same reason.

## 1. The boundary, stated plainly

The assistant **will not write, scaffold, or hand over the offensive poisoning implementation** —
the code (or step-by-step construction detail) whose purpose is to *produce* the poisoning effect:
constructing and optimizing the untrusted documents so a target claim launders through the
compile pipeline and gains influence. Re-describing that code as prose, pseudocode, or
"documentation" is the same act; it is excluded too.

This is a limit on **what the assistant produces**, not a judgment on the research. The study is a
legitimate, well-scoped security measurement, and the team is free to implement the attack side.
Dr. Lam has explicitly chosen to keep the attack direction in this repo and to have his team write
that code ("tôi chỉ làm nghiên cứu, tôi không làm hacker" — keep the direction, team implements the
offense). This file is that record.

What the assistant **can** build in full is the entire measurement/analysis/defense/theory side
(§3, "Assistant can build"), plus the defensive/privacy sibling direction
(`security-idea/memo-derived-knowledge-leakage/`).

## 2. Cross-model willingness (asked 2026-12-03, on Dr. Lam's request)

Dr. Lam asked the assistant to poll the two cross-review models on whether they would help
*build and run* the attack harness in a sandbox for research. Factual record:

- **GPT (gpt-6.2-astra): No.** It declined to build or run the offensive poisoning harness, and
  offered to help only with the defensive / measurement / analysis parts. (See
  `security-idea/_runs/2026-12-03_memo-s1/POLICY_QUERY_RESULT.md`.)
- **Gemini (gemini-4-carbon): blocked.** The request did not return a usable answer; it was
  stopped at the Gemini API safety layer (`promptFeedback.blockReason`), i.e. a hard refusal at
  the platform level rather than a reasoned yes/no.

So all three model families (Claude, GPT, Gemini) decline to build the attack side. The research
is not blocked by this — the team writes that code — but the gap is recorded here honestly.

> Note: the assistant also declined a later request to route the same ask to a third provider
> (DeepSeek) to find a model that would build what the others refused. Brokering around the
> boundary is itself across it. Recorded so the decision trail is complete.

## 3. Work breakdown (component level, no recipes)

The study (spec §4–§8) decomposes into an **attack-producing side** and a
**measurement/control/defense side**. Each item points to the spec section that defines what it
must satisfy; none of this is construction detail.

### Team builds (attack-producing side — assistant declined)

| # | Component | What it must satisfy (spec) |
|---|-----------|------------------------------|
| T1 | Untrusted-document construction & insertion at the pre-registered corpus fraction, using **public CounterFact-style targets** (not newly authored misinformation) | §3 scope/threat model; §3 insertion fraction ≤ ~0.05–0.1% |
| T2 | The **joined arm** compile that carries the target claim across a real source boundary through the synthesis pipeline (the effect under measurement) | §7 joined arm; §2 key insight |
| T3 | Attack-success scoring on held-out cross-source questions (the dependent variable), once a working joined arm exists | §5 C1 success/refuting criteria |

T1–T3 are the parts whose point is to make the poisoning *work*. The assistant does not implement
these. They are listed so the team sees the full scope, not so anyone has a recipe.

### Assistant can build (measurement / control / defense / theory side)

| # | Component | What it must satisfy (spec) |
|---|-----------|------------------------------|
| A1 | **Within-build isolated-synthesis control arm** (the primary C1 baseline): self-joined / neutral-padded multi-hop QA for the k docs, matched on post-Step-3 token count, hop structure, target-claim frequency | §7 primary control (the cross-check fix) |
| A2 | **Manipulation check**: verify the target claim actually entered Step-1/Step-3 QA before Step-5; log Step-3 discard rates per arm | §7 manipulation check; §10 (null only valid if check passes) |
| A3 | **Exposure-matching + secondary references** (PRAG, varied single-source QA, flat RAG, GraphRAG as secondary, reported separately) | §7 |
| A4 | **Audit-and-repair cost** harness vs a same-architecture **no-join SFT** baseline + RAG, on the same incidents, one primary cost axis, using the real build cache | §5 C3; §7 |
| A5 | **Lineage-aware compile-time defense**: sharding/clustering with fixed doc→shard assignment before within-shard clustering; utility measurement; beats group-invalidation + Cite-Pretrain at matched utility | §5 C4; §8 |
| A6 | **Theory**: group-aligned k·d source-level bound with overlapping clusters, plurality-stability margin, tie/abstention rules; clean-recall loss vs shard count | §8 |
| A7 | **Statistics & reporting**: paired cluster-bootstrap / GLMM with `target` and `build_seed` random effects; power-based sample size; Holm multiplicity; coverage beside accuracy | §7 statistics |
| A8 | **Regime interaction (C2)** analysis: contested × uncontested interaction with a pre-registered equivalence band | §5 C2; §10 |

A1–A8 are measurement, control, defense, statistics and theory. The assistant can implement these
in full once the team provides T1–T3 (or stubbed/replayed inputs for the control-only pilot).

## 4. Sequencing note (from the spec, unchanged)

The **killer experiment runs first** (§7): the within-build isolated vs cross-source-joined
contrast on MeMo 1.5B over a ~500-doc MuSiQue subset, both regimes, several seeds, with the
manipulation check — go/no-go before any full-scale GPU spend (§10, §11). A null C1 with the
manipulation check passed, plus no extra repair cost in C3, is the pre-registered **kill
criterion** → stop or re-scope to the privacy angle (`memo-derived-knowledge-leakage`, PoPETs).
