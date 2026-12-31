# Learning State

> **Purpose:** Track what the learner has actually demonstrated they understand while building the Collaborative Learning Platform.
>
> **Hard rule:** Explanation does not equal understanding. Move a concept into **Understands** only after it is demonstrated through reasoning, implementation, debugging, prediction, explanation, a checkpoint, or an assignment.

## Curriculum Alignment

- Curriculum: `docs/MASTER_CURRICULUM.md`.
- Current teaching position must align with `MILESTONE_STATUS.md`.
- Follow the Teaching Contract and single **Authoritative Step-by-Step Milestone Sequence**.
- Do not skip ahead merely because a future topic is related.
- Additional core topics from `MASTER_CURRICULUM.md` §79.1 are taught in the milestone they are tagged with.

## Current Milestone

**Milestone 0 — Architecture Orientation and System HLD**

**Learning status:** IN PROGRESS — Phase 1, Section 0.1; Concepts 1–7 verified; Concept 8 — Reliability NOT STARTED. Week 1 of `WEEKLY_ROADMAP_2027.md` begins on 2027-01-01 with Availability already verified.

## Reset Record

On **2026-12-03**, the learner requested to restart from the very beginning **without changing the master curriculum**. Previous teaching progress, understanding checks, misconceptions, and milestones are no longer credited as progress in the new run. They remain recoverable from Git history but should not influence progression unless newly demonstrated.

This is a reset of curriculum tracking, not an assertion that the learner has no prior knowledge.

## Understands

_Entry format:_ `- <concept> — <evidence type> — <YYYY-MM-DD> — Milestone N, Section N.x` (see curriculum: *Evidence format for understanding entries*).

- Functional vs non-functional requirements; purpose of architecture; architecture pressures and avoiding premature complexity — answers and food-delivery transfer (4/4) — 2026-12-14 — Milestone 0, Section 0.1, Concept 1.
- Scalability vs performance; load/capacity; shared bottlenecks — answers (3.5/4 initially, 2026-12-15) and successful reinforcement distinguishing insufficient capacity from poor scalability — 2026-12-19 (checkpoint review) — Milestone 0, Section 0.1, Concept 2.
- Vertical scaling, resource utilization, non-proportional performance, single point of failure, investigating the bottleneck before scaling — answers (4.5/5; Q4 refinement explained) — 2026-12-19 — Milestone 0, Section 0.1, Concept 3.
- Horizontal scaling vs microservices: replicas of the same whole application do not create microservices — answer Q1 — 2026-12-19 — Milestone 0, Section 0.1, Concept 4.
- Load balancer routing rules and health checks; private RAM session state is unavailable to other instances; shared session storage addresses this — answers Q2–Q3 — 2026-12-19 — Milestone 0, Section 0.1, Concept 4.
- Capacity after one server failure: four servers at 500 active students each provide 2,000 capacity; three provide 1,500, leaving a 300-student capacity shortfall at 1,800 demand — numerical reasoning Q4 (failure-outcome interpretation subsequently verified in final reinforcement) — 2026-12-19 — Milestone 0, Section 0.1, Concept 4.
- Availability-driven horizontal scaling even at low workload; remaining servers must have sufficient capacity and multiple servers alone do not guarantee availability — banking transfer answer Q6 — 2026-12-19 — Milestone 0, Section 0.1, Concept 4.

- Horizontal scaling overload outcomes: active-student capacity shortfall does not imply an exact failed-request count; requests can all succeed more slowly before timeout — final reinforcement answer Q1 (2/2 overall) — 2026-12-22 (checkpoint confirmed by continuation) — Milestone 0, Section 0.1, Concept 4.
- Horizontal scaling limits: a sufficient database and total application capacity do not prevent an overloaded individual replica; uneven routing can cause delays, drops or crashes; improve workload distribution — final reinforcement answer Q2 — 2026-12-22 (checkpoint confirmed by continuation) — Milestone 0, Section 0.1, Concept 4.
- Elasticity vs scalability; over/under-provisioning; autoscaling delay and scheduled scaling; thrashing, separate thresholds and cooldown; safe scale-in via stopping new work and completing ongoing requests — answers Q1–Q5 (5.5/6 overall) — 2026-12-28 — Milestone 0, Section 0.1, Concept 5.
- Elasticity after a predictable sale: unnecessary running instances increase cost; safely reduce capacity using measured CPU/RAM and request demand, rather than retaining peak allocation — reinforcement answer, passed after partial Q6; refinements on residual workload and spare capacity explained — 2026-12-29 (checkpoint review) — Milestone 0, Section 0.1, Concept 5.
- Latency vs throughput and requirement-driven choice; concurrency throughput calculation (2 vs 20 RPS with unchanged 500 ms latency); P95/P99 meaning and averages hiding slow requests; sustained excess demand vs failed-request count; measured scalability at target P95 and successful throughput; concurrent critical path and optimizing the slow required operation — six answers (6/6), including food-delivery transfer — 2026-12-29 — Milestone 0, Section 0.1, Concept 6.

- Availability vs response latency; time-based availability calculation and target comparison (45 minutes in 30 days misses 99.9%); redundancy vs failover; business impact, acceptable downtime and cost-driven availability targets — initial answers Q1–Q3 and Q6 — 2026-12-31 — Milestone 0, Section 0.1, Concept 7.
- Single point of failure vs performance bottleneck; database redundancy through a secondary kept updated from the primary and automatic/manual failover; capacity before/after failures, spare capacity and shortfall; failover does not fix insufficient capacity; low CPU can coexist with saturated disk and slow responses; demand above remaining capacity can cause delays or failures — reinforcement R1/R2 and final F1/F2 (2/2) — 2026-12-31 — Milestone 0, Section 0.1, Concept 7.

## Partially Understands

No outstanding concept-level partial understanding requiring reinforcement at this checkpoint. Concepts 4, 5 and 7 initially had partial answers and subsequently passed reinforcement; their history is preserved below.

## Needs Reinforcement

No mandatory reinforcement pending. During later practical work revisit: elasticity can be manual or automatic; verify the whole system's capacity before pre-scaling; reduce capacity according to measured residual demand and safe draining; the average includes slow observations but can hide their distribution. For Availability, revisit time-based vs request-based measurement boundaries, planned maintenance exclusions, in-flight requests and failure-detection delay, secondary database update lag and safe primary recovery, and per-function availability targets during applicable implementation milestones. A 600 RPS capacity shortfall is not an exact failed-request count; this units refinement was reiterated after F2. These refinements were explained, not separately re-tested; do not claim independent verification beyond the answers recorded.

## Misconceptions / Weak Areas

- Previously interpreted a 300-active-student capacity shortfall as exactly 300 failed requests — answer Q4 — 2026-12-19 — Milestone 0, Section 0.1, Concept 4; resolved by final reinforcement.
- Previously described horizontal scaling as a last choice for startups — answer Q4 — 2026-12-19 — Milestone 0, Section 0.1, Concept 3; Concept 4 Q6 demonstrated availability-driven selection.
- Initially offered only database-related causes of non-proportional horizontal scaling — reinforcement answer Q2.C — subsequent Concept 4 reinforcement; resolved by explaining uneven load distribution.
- Initially focused on adding resources during festival-sale scaling, omitted post-sale release and pre-event capacity verification — answer Q6 — 2026-12-28 — Milestone 0, Section 0.1, Concept 5; post-sale scale-in and cost reasoning verified by reinforcement, pre-event capacity verification explained and retained for practical work.
- Initially described elasticity as necessarily automatic; manual elasticity vs autoscaling clarified — answer Q1 — 2026-12-28 — Milestone 0, Section 0.1, Concept 5.
- Said averages do not take the slowest requests into account; clarified that averages include them but can obscure distribution — answer Q3 — 2026-12-29 — Milestone 0, Section 0.1, Concept 6. Core percentile interpretation and reason averages mislead demonstrated.

- Initially called the failed single database a bottleneck without performance evidence and gave only a vague investigation; later assumed 10% CPU ruled out bottlenecks — Concept 7 Q4, R1.A — 2026-12-31; resolved in R1.B/C and F1.
- Initially called 500 RPS the remaining capacity instead of the shortfall after a failure (3,000 remaining vs 3,500 demand); later reversed the comparison in wording despite correct arithmetic — Concept 7 Q5, R2.E — 2026-12-31; resolved in R2.A–D and F2.

## Resolved Misconceptions

- Poor performance at higher load with unchanged resources does not prove poor scalability; learner explained that increasing servers from one to four restored acceptable response time under four times the workload — reinforcement answer — 2026-12-19 (checkpoint review) — Milestone 0, Section 0.1, Concept 2.

- Capacity shortfall does not imply exact request failures; user explained all requests may succeed with higher latency within their timeouts — final reinforcement answer Q1 — 2026-12-22 (checkpoint confirmed by continuation) — Milestone 0, Section 0.1, Concept 4.
- Non-proportional scaling can result from uneven load despite sufficient total capacity; learner explained overloaded replica and improved routing — final reinforcement answer Q2 — 2026-12-22 (checkpoint confirmed by continuation) — Milestone 0, Section 0.1, Concept 4.
- Horizontal scaling is a requirements-driven option even with enough single-instance capacity — banking transfer answer Q6 — 2026-12-19 — Milestone 0, Section 0.1, Concept 4.
- Elasticity must also release unnecessary resources after demand falls; learner identified over-provisioning cost and metric-driven scale-in — reinforcement answer — 2026-12-29 (checkpoint review) — Milestone 0, Section 0.1, Concept 5.

- Availability: low CPU alone does not rule out a database bottleneck; a saturated disk can cause slow responses. A single database can be a single point of failure regardless of its performance; secondary database and failover reasoning demonstrated — R1.B/C and F1 — 2026-12-31 — Milestone 0, Section 0.1, Concept 7.
- Availability capacity: remaining capacity 2,400 RPS is below demand 3,000 RPS; shortfall 600 RPS can cause delays or failures despite successful failover — R2.A–D and F2 — 2026-12-31 — Milestone 0, Section 0.1, Concept 7.

## Completed Understanding Checks

- Concept 1 — 4/4, passed (2026-12-14).
- Concept 2 — 3.5/4 initially (2026-12-15); follow-up reinforcement passed before Concept 3.
- Concept 3 — 4.5/5, passed with correction (2026-12-19).
- Concept 4 — 5/6 (2026-12-19); Q1, Q2, Q3, Q6 correct; Q4 and Q5 partial. Initial reinforcement left Q1.C and Q2.C unresolved; final reinforcement 2/2 passed before Concept 5 (confirmed 2026-12-22).
- Concept 5 — 5.5/6 (2026-12-28); Q6 partial. Post-sale over-provisioning/cost and metric-driven scale-in reinforcement passed before Concept 6 (confirmed at 2026-12-29 checkpoint).
- Concept 6 — 6/6 (2026-12-29); passed, no further reinforcement required; minor average-latency wording correction explained.

- Concept 7 — 5/6 initial (Q4/Q5 partial; original reported 4.5/6 corrected to the sum 5/6); first reinforcement 7/8 (R1.A/R2.E partial); final reinforcement 2/2, passed (2026-12-31). No mandatory reinforcement pending.

## Assignment History

No milestone assignment has been submitted or graded in the restarted run.

## Current Assignment Status

No active milestone assignment yet.

## Parking Lot

- At Milestone 25, explicitly teach why and when a standalone Search Service is justified instead of Course Service + PostgreSQL search. Begin from the simpler approach, identify concrete needs that motivate a separate Search boundary/OpenSearch, explain tradeoffs and when not to split, and teach OpenSearch from zero. This is a retained future teaching preference, not completed progress.

## Current Checkpoint

**Milestone 0 → Phase 1 — Architecture Fundamentals → Section 0.1 — Engineering problems and architecture pressures → Concept 8 — Reliability (not started).**

Seven of 15 working concepts verified (46.67%). Week 1 target: 1/5 verified (20%; Availability), four remaining (Reliability, Fault tolerance, Data consistency, Security) as of 2026-12-31, before official Week 1 (2027-01-01–07). No section or milestone completed. No implementation, performance tests, scaling experiments or architecture decisions performed. The new continuous practical verification requirement is a future implementation obligation, not completed work.

The agreed five-phase grouping and 15-concept working plan are recorded in `MILESTONE_STATUS.md` for consistent navigation, not as a replacement for the authoritative curriculum. Do not presume unverified concepts or technologies are understood.

## Teaching Approach Requirement

For architecture/design topics, continue showing the reasoning path explicitly:

```text
raw problem -> actors/actions -> business question -> rules/data -> consistency needs -> authoritative owner -> alternatives -> boundary choice -> named context/service -> transfer to a new example
```

> **Canonical copy:** these rules now also live in `MASTER_CURRICULUM.md` → *Learner-Specific Depth-First Teaching Preferences (Canonical Copy)*. This file keeps a mirror copy. If they differ, the curriculum copy wins unless the learner explicitly changes it. A tracking reset must not delete these rules.
>
> **Response level:** each normal reply is a *concept reply* (one concept, 6-part structure, understanding questions, wait for `next`). The full milestone ending is used only once at the end of a milestone — see curriculum *Response Levels*.

### Learner-specific depth-first teaching rules — HARD REQUIREMENT

1. Teach **one concept at a time**. Do not introduce the next concept until the learner has answered the understanding questions and explicitly says `next`.
2. Prefer **in-depth teaching over high-level coverage**.
3. Do not skip details because they appear obvious, basic, or implied.
4. Explain unfamiliar technical words in simple English before using them as prerequisites.
5. For each concept, teach in this structure:
   - **The problem**;
   - **The solution**;
   - **Simple real-life example / analogy**;
   - **What goes wrong if we do it the other way**;
   - **Key points for notes**;
   - **One-line summary**.
6. Use short sentences and simple English without reducing technical depth.
7. Explain **why** each design/implementation choice exists.
8. When connecting to an earlier concept, give a one-line reminder.
9. Where relevant, include runtime behavior, failure behavior, alternatives, tradeoffs, production implications, and project application.
10. End each concept with a few understanding questions and wait for the learner's answer.
11. If an answer reveals a gap, re-explain that exact gap before moving on.
12. Do not compress multiple concepts merely to shorten a response.
13. Never treat a broad architecture diagram as proof that each component is understood.

**Depth-over-breadth rule:** when forced to choose between covering more topics quickly and teaching the current concept thoroughly, choose thorough understanding of the current concept.

**Transfer question (addition):** where it fits, end an architecture concept with one short question applying the same reasoning to a different system (e.g. food delivery, banking, ticket booking), to check the principle and not only this project's answer.

## Next Teaching Step

**Milestone 0 → Phase 1 → Section 0.1 → Concept 8 — Reliability (NOT STARTED).**

Concepts 1–7 are verified; no mandatory reinforcement is pending. Learner requested stopping on 2026-12-31 after Availability. When the learner explicitly resumes, teach Reliability from the beginning only: the problem, dependable correct operation over a specified period/conditions, distinction from Availability, simple examples of failure and recovery, relevant business tradeoffs and project application. Follow the six-part concept structure, explain new terms before using them, ask understanding questions including a transfer example, and wait for demonstrated understanding and explicit `next` before Concept 9 — Fault tolerance. Week 1 planned dates are 2027-01-01–07; C7 is already verified; C8–11 remain. Do not skip concepts to match calendar dates.

Retain the 15-concept Section 0.1 working plan. No code or infrastructure work before Milestone 0 completion. During future implementation, follow the master curriculum's **Continuous practical engineering verification** requirement: connect taught quality attributes to actual code, executed tests and reproducible evidence as soon as applicable; do not claim unrun tests passed.

The master curriculum, repository, and project architecture decision history remain authoritative.

## Session Log

- **2026-12-12** — Curriculum documentation updated (clarified concept vs milestone replies, canonical copy of teaching preferences, evidence format, context loading map, §79.1 gap-fill microservice topics, §79.2 core path / pacing / cloud cost guardrails). **No learning progress changed.** Starting position remains Milestone 0, Section 0.1.

- **2026-12-19** — Checkpoint for restarted run: Concepts 1–3 verified; Concept 4 taught and assessed (5/6), targeted reinforcement pending on overload outcomes and non-proportional scaling. Learner chose to resume tomorrow. Recorded five-phase and 15-concept working plan in milestone status. No implementation or architecture decisions.

- **2026-12-29** — Saved Concepts 4–6: horizontal scaling final reinforcement 2/2; elasticity 5.5/6 plus successful reinforcement; performance 6/6. Section 0.1 now 6/15 verified. Learner explicitly requested actual implementation-stage evaluation of scaling, performance and other engineering qualities. Added continuous practical engineering verification to the master curriculum without changing learning objectives, order, technology stack or project scope. No implementation/testing has started. Next: Concept 7 — Availability.

- **2026-12-30** — Learner requested a weekly 10-month roadmap (2027-01-01–2027-10-31) and new-chat continuity; explicitly clarified Concept 7 NOT STARTED. Added `WEEKLY_ROADMAP_2027.md` and curriculum resume pointer. No new concept taught for credit or verified, no assignment, implementation, runtime test, or architecture decision; progress remains 6/15. Next: Week 1, Concept 7 — Availability from the beginning.

- **2026-12-31** — Availability taught and verified before official Week 1. Initial 5/6 (corrected score), first reinforcement 7/8, final reinforcement 2/2. Resolved bottleneck vs single point of failure, database redundancy/failover, remaining capacity vs spare/shortfall and low CPU vs disk saturation. Section 0.1: 7/15 (46.67%); Week 1: 1/5 (20%), four concepts remain. Learner requested stopping today and saving Git checkpoint; next Concept 8 — Reliability NOT STARTED. No milestone assignment, implementation, runtime test or project-specific architecture decision. Weekly roadmap dates and scope unchanged.

## Session Update Rule

At the end of every substantial learning/building session, update this file with newly demonstrated understanding, weak areas, checks/assignments, deferred topics, and one precise **Next Teaching Step**.
