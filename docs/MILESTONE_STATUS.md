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

**Status:** IN PROGRESS — Phase 1, Section 0.1, Concept 10 — Data consistency NOT STARTED; no sections or milestones completed. Week 1 (2027-01-01–07) per `WEEKLY_ROADMAP_2027.md`: Availability, Reliability and Fault tolerance verified.

## Completed Milestones

None.

## Implemented

No application or service implementation has started. The verified repository root currently contains only the `docs/` directory.

## Learning / Architecture Work Completed in the New Run

The learner requested a full restart on **2026-12-03**. Pre-reset learning remains uncredited; previous versions remain in Git history.

New-run progress as of **2027-01-02**:
- Concept 1 — Why do we need software architecture? Verified (4/4).
- Concept 2 — Scalability. Verified after reinforcement (initial 3.5/4).
- Concept 3 — Vertical scaling. Verified (4.5/5; requirements-driven scaling correction explained).
- Concept 4 — Horizontal scaling. Verified (5/6 initially; final reinforcement 2/2 on capacity shortfall vs request failures and uneven workload distribution).
- Concept 5 — Elasticity. Verified (5.5/6 plus successful reinforcement on post-sale over-provisioning and metric-driven scale-in).
- Concept 6 — Performance — Latency and throughput. Verified (6/6; no further reinforcement required).
- Concept 7 — Availability. Verified (initial 5/6, first reinforcement 7/8, final reinforcement 2/2; database single point of failure vs performance bottleneck, redundancy/failover and capacity reasoning demonstrated).
- Concept 8 — Reliability. Verified (initial 5/6; final reinforcement 2/2 on matching time units, availability calculation and correctness-based availability, confirmed before Concept 9).
- Concept 9 — Fault tolerance. Verified (initial 5/6; final reinforcement 2/2 on uncertain payment outcomes, pending status/provider verification, and graceful degradation that preserves unaffected course features while blocking new purchases).
- No application code, infrastructure, architecture artifacts, durable architecture decisions or milestone assignment.

The authoritative curriculum's original learning scope, order, technology choices and project objectives are unchanged. An additive practical engineering verification requirement was introduced on 2026-12-29 at the learner's request.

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
| 4 | Horizontal scaling | Verified |
| 5 | Elasticity | Verified |
| 6 | Performance — Latency and throughput | Verified |
| 7 | Availability | Verified |
| 8 | Reliability | Verified |
| 9 | Fault tolerance | Verified |
| 10 | Data consistency | Pending |
| 11 | Security | Pending |
| 12 | Maintainability | Pending |
| 13 | Operational complexity | Pending |
| 14 | Infrastructure cost and cost efficiency | Pending |
| 15 | Architectural tradeoffs | Pending |

**Progress:** 9/15 verified (60%); 0/6 Phase 1 sections complete; 0/21 Milestone 0 sections complete. Additional required curriculum topics must not be skipped.

## Relevant Files / Components

- `docs/MASTER_CURRICULUM.md` — authoritative curriculum; learning scope and order unchanged;
  - **2026-12-12 update:** curriculum improved additively (no content removed): Response Levels clarification, canonical Learner-Specific Teaching Preferences, evidence format, Context Loading Map, §79.1 gap-fill microservice topics, §79.2 core path / pacing / cloud cost guardrails, extra common mistakes. Three sentences were reworded (tool-neutral wording; "taught in this conversation" now also counts `LEARNING_STATE.md`).
  - **2026-12-29 update:** added Continuous practical engineering verification under the production-grade definition of done; requires actual implementation-stage tests, measurable targets, reproducible evidence, before/after comparisons, honest blocked/deferred status, and integrated final verification within existing milestones and cost guardrails.
- `docs/WEEKLY_ROADMAP_2027.md` — weekly pacing targets for 2027-01-01–2027-10-31, full required scope; not completion evidence;
- `docs/MILESTONE_STATUS.md` — engineering and learning-position tracking;
- `docs/LEARNING_STATE.md` — demonstrated learner understanding and next teaching step;
- `docs/DECISIONS.md` — unchanged, currently no project-specific ADRs.

No implementation files or infrastructure are active yet.

## Verification Performed Since Reset

- Inspected current repository files and branch content.
- Verified that repository root contains only `docs/`.
- Verified `DECISIONS.md` contains no project-specific architecture decisions.
- New-run understanding checks: Concepts 1–9 verified; Concepts 8 and 9 initial 5/6 each, final reinforcement 2/2 each (see `LEARNING_STATE.md` for evidence and reinforcement history).
- No implementation tests exist to run at this stage.
- 2026-12-12: verified repository still contains only `docs/`; documentation-only update, no progress change.

## Practical engineering verification (future implementation)

Follow the master curriculum's **Continuous practical engineering verification** requirement as each relevant implementation milestone is reached. Record actual test commands/results, environment, workload, acceptance criteria, measured latency/throughput/errors/resource usage, scaling and failure behavior, bottlenecks, before/after comparisons, and blocked/deferred checks with an exact follow-up. Cover all applicable functional and non-functional attributes, not only happy-path features. Keep existing dedicated verification milestones in order and perform deeper integrated checks there; honor local-first and cloud cost guardrails.

**Status:** NOT STARTED / not applicable yet — no runnable application, infrastructure or test suite exists. Concept understanding is not implementation evidence. No runtime performance, scalability, availability, security or other quality claims have been verified.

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

**Phase 1 → Section 0.1 → Concept 10 — Data consistency (not started).** Nine of 15 working concepts verified (60%). Week 1 (2027-01-01–07): 3/5 verified (60%), C10–11 remaining. No application implementation or runtime tests performed. No pre-reset learning credited.

## Next Engineering Step

**No code or infrastructure action yet.**

**Exact next teaching step:** **Milestone 0 → Phase 1 → Section 0.1 → Concept 10 — Data consistency (NOT STARTED).** No mandatory reinforcement pending. Teach from the beginning only when learner explicitly asks to continue; verify understanding and wait for explicit `next` before Concept 11 — Security. Follow simple-English, revision-friendly, interview-ready teaching requirements and project application. See `LEARNING_STATE.md` for precise scope and suggested pacing.

Do not begin implementation before the required Milestone 0 assignment and completion gate. During applicable implementation milestones, execute and record practical engineering verification under the new curriculum requirement.

## 2026-12-30 planning checkpoint

Added the learner-requested ten-month weekly plan and new-chat resume instructions. Planning only: no concepts newly verified, no implementation or runtime tests, no project-specific ADR. Progress remains 6/15 (40% of Section 0.1); Concept 7 NOT STARTED. Dates are targets and the actual checkpoint controls progression.

## 2026-12-31 learning checkpoint

Availability verified: initial 5/6 (corrected from 4.5/6), first reinforcement 7/8, final reinforcement 2/2. No mandatory reinforcement pending. Section 0.1: 7/15 (46.67%); Week 1 (2027-01-01–07) target: 1/5 (20%) verified before official start; Reliability, Fault tolerance, Data consistency and Security remain. Learner requested stopping today and saving progress. No code, infrastructure, runtime verification, milestone assignment, completed section/milestone or project-specific ADR. The historical 2026-12-30 starting checkpoint and weekly roadmap remain unchanged; actual checkpoint controls resumption. No change to syllabus or target dates.

## 2027-01-01 learning checkpoint

Week 1 Day 1: Reliability taught and initially assessed 5/6; Q2/Q6 reinforcement pending. Verified section progress unchanged at 7/15 (46.67%); Week 1 1/5 (20%); four concepts not yet fully verified, three not started. Learner asked to stop and do Fault tolerance tomorrow after the reinforcement gate. Curriculum updated additively with simple English, memorable definitions and examples, compact revision notes and interview-ready explanations, without changing mandatory content, technical depth, gates, technology or timeline. No code/infrastructure, runtime testing, milestone assignment or architecture decisions. Weekly roadmap unchanged; daily pacing suggested in learning state.

## 2027-01-02 learning checkpoint

Reliability and Fault tolerance verified, each initial 5/6 plus final reinforcement 2/2. Section 0.1 9/15 (60%); Week 1 3/5 (60%). Data consistency and Security remain; Concept 10 not started. No mandatory reinforcement pending. Payment pending-state and provider-status reconciliation, and isolation of payment and notification failures, were learning examples, not adopted project-specific ADRs or implementation evidence. Learner reaffirmed real implementation and testing of these applicable mechanisms; existing curriculum and continuous practical verification requirements cover them. No code, tests, assignment, completed section or milestone. Weekly roadmap and master curriculum unchanged.

## Session Update Rule

At the end of every substantial learning/building session, update this file with actual current milestone/status, implemented work, remaining work, verification performed, completion-gate state, and one precise **Next Engineering Step**.
