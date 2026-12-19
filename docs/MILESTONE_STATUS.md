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

**Status:** IN PROGRESS — Phase 1, Section 0.1, Concept 4 (reinforcement pending); no sections or milestones completed.

## Completed Milestones

None.

## Implemented

No application or service implementation has started. The verified repository root currently contains only the `docs/` directory.

## Learning / Architecture Work Completed in the New Run

The learner requested a full restart on **2026-12-03**. Pre-reset learning remains uncredited; previous versions remain in Git history.

New-run progress as of **2026-12-19**:
- Concept 1 — Why do we need software architecture? Verified (4/4).
- Concept 2 — Scalability. Verified after reinforcement (initial 3.5/4).
- Concept 3 — Vertical scaling. Verified (4.5/5; requirements-driven scaling correction explained).
- Concept 4 — Horizontal scaling. Taught and assessed (5/6); reinforcement pending on capacity shortfall vs actual failures and non-proportional scaling. Demonstrated subtopics are recorded in `LEARNING_STATE.md`.
- No application code, infrastructure, architecture artifacts, durable architecture decisions or milestone assignment.

The authoritative curriculum and its teaching scope are unchanged.

## Still Pending

Continue **Milestone 0** in Section 0.1 following the master curriculum and teaching contract. No section is fully complete in the restarted run.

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

## Agreed phase grouping (learning and note-taking only)

The authoritative curriculum defines 21 sections; these five phases group them without altering order or scope. Use Milestone → Phase → Section → Concept consistently.

| Phase | Topic | Sections |
| --- | --- | --- |
| 1 | Architecture Fundamentals | 0.1–0.6 |
| 2 | Service Boundaries and Data Ownership | 0.7–0.10 |
| 3 | Service Communication | 0.11–0.13 |
| 4 | Designing Our Actual Platform | 0.14–0.18 |
| 5 | Understanding Verification and Assignment | 0.19–0.21 |

## Section 0.1 — Working concept plan

The 15-concept plan presented on 2026-12-18 is a working breakdown for depth-first teaching, not a replacement for the master curriculum. Later sections revisit relevant topics in greater technical depth.

| Concept | Topic | Status |
| --- | --- | --- |
| 1 | Why do we need software architecture? | Verified |
| 2 | Scalability | Verified |
| 3 | Vertical scaling | Verified |
| 4 | Horizontal scaling | Taught; reinforcement pending |
| 5 | Elasticity | Pending |
| 6 | Performance — Latency and throughput | Pending |
| 7 | Availability | Pending |
| 8 | Reliability | Pending |
| 9 | Fault tolerance | Pending |
| 10 | Data consistency | Pending |
| 11 | Security | Pending |
| 12 | Maintainability | Pending |
| 13 | Operational complexity | Pending |
| 14 | Infrastructure cost and cost efficiency | Pending |
| 15 | Architectural tradeoffs | Pending |

**Progress:** 3/15 verified (20%); 0/6 Phase 1 sections complete; 0/21 Milestone 0 sections complete. Additional required curriculum topics must not be skipped.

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
- New-run understanding checks: Concepts 1–3 verified; Concept 4 assessed, targeted reinforcement pending (see `LEARNING_STATE.md`).
- No implementation tests exist to run at this stage.
- 2026-12-12: verified repository still contains only `docs/`; documentation-only update, no progress change.

## Current Milestone Completion Gate

- [x] Problem and motivation introduced in the new run.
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

**Phase 1 → Section 0.1 → Concept 4 — Horizontal scaling (reinforcement pending).** Three of 15 working concepts verified. No application implementation performed. No pre-reset learning credited.

## Next Engineering Step

**No code or infrastructure action yet.**

**Exact next teaching step:** **Milestone 0 → Phase 1 → Section 0.1 → Concept 4 — Horizontal scaling**, targeted reinforcement on active students vs requests, capacity shortfall vs failure count, and why shared bottlenecks or other limits prevent proportional scaling. The exact questions are in `LEARNING_STATE.md`. After successful answers and explicit `next`, teach **Concept 5 — Elasticity**. Learner intends to resume 2026-12-20.

Do not begin implementation before the required Milestone 0 assignment and completion gate.

## Session Update Rule

At the end of every substantial learning/building session, update this file with actual current milestone/status, implemented work, remaining work, verification performed, completion-gate state, and one precise **Next Engineering Step**.
