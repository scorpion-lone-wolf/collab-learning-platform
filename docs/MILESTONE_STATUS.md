# Milestone Status

> **Purpose:** Track the actual engineering state of the Collaborative Learning Platform.
>
> **Source-of-truth rule:** The current repository is authoritative for what code/infrastructure actually exists. `MASTER_CURRICULUM.md` is authoritative for milestone order and required scope. If this file disagrees with the repository, inspect the repository and correct this file.

## Curriculum Alignment

- Curriculum: `docs/MASTER_CURRICULUM.md`
- Progression source: **Authoritative Step-by-Step Milestone Sequence** in `MASTER_CURRICULUM.md`.
- Do not use alternate or historical milestone sequences.
- The Milestone 0 working lesson breakdown below is now also recorded in the curriculum's Authoritative Sequence (Milestone 0 entry).
- When teaching Milestone N, include every `MASTER_CURRICULUM.md` §79.1 item tagged with Milestone N.
- A milestone is complete only after its applicable definition-of-done items, checkpoint, assignment, and grading gate are satisfied.

## Current Milestone

**Milestone 0 — Architecture Orientation and System HLD**

**Status:** NOT STARTED — ready to restart at the beginning.

## Completed Milestones

None.

## Implemented

No application or service implementation has started. The verified repository root currently contains only the `docs/` directory.

## Learning / Architecture Work Completed in the New Run

None credited yet. The learner explicitly requested a complete restart on **2026-12-03**. Previous conversation explanations and understanding checks are **not carried forward as completed curriculum progress**. The previous file versions remain in Git commit history if needed.

The existing authoritative curriculum and its teaching scope are unchanged.

## Still Pending

Start **Milestone 0** from its first topic, following the master curriculum and teaching contract. Previous sections 0.1–0.14 are no longer marked complete.

Remaining section order:

- 0.1 — Engineering problem / architecture pressures;
- 0.2 — Monolith;
- 0.3 — Modular monolith;
- 0.4 — Microservices;
- 0.5 — Monolith vs modular monolith vs microservices;
  - also: strangler fig migration; splitting data when extracting a service (§79.1.4, §79.1.10);
- 0.6 — Why microservices are difficult;
  - also: fallacies of distributed computing; microservice anti-patterns (§79.1.3, §79.1.10);
- 0.7 — Business capabilities and bounded contexts;
  - also: ubiquitous language; context mapping (ACL, shared kernel, customer/supplier); Conway's law (§79.1.1, §79.1.2);
- 0.8 — Service responsibility mapping foundations;
- 0.9 — Data ownership and database-per-service;
  - also: aggregates and invariants; CAP/PACELC; consistency models; cross-service queries (§79.1.1, §79.1.3, §79.1.4);
- 0.10 — Service contracts;
- 0.11 — Synchronous communication;
- 0.12 — Asynchronous communication;
  - also: domain events vs integration events (§79.1.5);
- 0.13 — Sync vs async decision-making;
- 0.14 — First Collaborative Learning Platform HLD;
- 0.15 — Service responsibility map;
- 0.16 — First Architecture Decision Records;
- 0.17 — Failure and operational thinking;
  - also: zero-trust preview (§79.1.8);
- 0.18 — Architecture review;
- 0.19 — Checkpoint;
- 0.20 — Mandatory Milestone 0 assignment;
- 0.21 — Milestone 0 completion gate.

Keep the complete scope of the original master curriculum; the list above is the working lesson breakdown, not a replacement specification.

## Relevant Files / Components

- `docs/MASTER_CURRICULUM.md` — unchanged authoritative curriculum;
  - **2026-12-12 update:** curriculum improved additively (no content removed): Response Levels clarification, canonical Learner-Specific Teaching Preferences, evidence format, Context Loading Map, §79.1 gap-fill microservice topics, §79.2 core path / pacing / cloud cost guardrails, extra common mistakes. Three sentences were reworded (tool-neutral wording; "taught in this conversation" now also counts `LEARNING_STATE.md`).
- `docs/MILESTONE_STATUS.md` — reset engineering tracking;
- `docs/LEARNING_STATE.md` — reset learner tracking;
- `docs/DECISIONS.md` — unchanged, currently no project-specific ADRs.

No implementation files or infrastructure are active yet.

## Verification Performed Since Reset

- Inspected current repository files and branch content.
- Verified that repository root contains only `docs/`.
- Verified `DECISIONS.md` contains no project-specific architecture decisions.
- No new curriculum understanding checks have been completed or graded since the restart.
- No implementation tests exist to run at this stage.
- 2026-12-12: verified repository still contains only `docs/`; documentation-only update, no progress change.

## Current Milestone Completion Gate

- [ ] Problem and motivation introduced in the new run.
- [ ] Monolith / modular-monolith / microservice mental models explained.
- [ ] Initial tradeoffs discussed.
- [ ] High-level architecture responsibilities and boundaries fully defined.
- [ ] Required Milestone 0 artifacts produced.
- [ ] Important failure/operational implications fully reviewed.
- [ ] Common mistakes and production best practices fully reviewed.
- [ ] Checkpoint completed.
- [ ] Mandatory assignment completed and graded.
- [ ] Architecture/documentation updated as required.

## Current Checkpoint

**Restart baseline.** Milestone 0 has not started in the new run. No earlier lesson or checkpoint is pre-approved. No application implementation has been performed.

## Next Engineering Step

**No code or infrastructure action yet.**

**Exact next teaching step:** **Milestone 0, Section 0.1 — Engineering problem / architecture pressures**, from the beginning. Start with the collaborative learning platform's real product and engineering problem, explain why architecture choices matter, define every new term before using it, use a simple mental model, and end the single concept with a short understanding check. Wait for the learner to answer and explicitly say `next` before starting the next concept.

Do not begin implementation before the required Milestone 0 assignment and completion gate.

## Session Update Rule

At the end of every substantial learning/building session, update this file with actual current milestone/status, implemented work, remaining work, verification performed, completion-gate state, and one precise **Next Engineering Step**.
