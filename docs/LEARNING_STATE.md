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

**Learning status:** IN PROGRESS — Phase 1, Section 0.1; three concepts verified, Concept 4 reinforcement pending.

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
- Capacity after one server failure: four servers at 500 active students each provide 2,000 capacity; three provide 1,500, leaving a 300-student capacity shortfall at 1,800 demand — numerical reasoning Q4 (failure-outcome interpretation pending) — 2026-12-19 — Milestone 0, Section 0.1, Concept 4.
- Availability-driven horizontal scaling even at low workload; remaining servers must have sufficient capacity and multiple servers alone do not guarantee availability — banking transfer answer Q6 — 2026-12-19 — Milestone 0, Section 0.1, Concept 4.

## Partially Understands

- Concept 4 — Horizontal scaling: proportional scaling limits and overload outcomes — Q4–Q5, 5/6 overall; correct capacity arithmetic and identification of a database bottleneck, incomplete explanation of request failures and other limits — 2026-12-19 — Milestone 0, Section 0.1.

## Needs Reinforcement

- Distinguish active students from requests; a capacity shortfall does not imply an exact count of failed requests. Requests can wait, slow down, be rejected or fail.
- Explain why adding application instances may not scale the whole system proportionally: shared bottlenecks, uneven load, work that cannot be divided, network limits or coordination overhead.

## Misconceptions / Weak Areas

- Interpreted a capacity shortfall of 300 active students as exactly 300 failed requests; correction explained, confirmation pending — answer Q4 — 2026-12-19 — Milestone 0, Section 0.1, Concept 4.
- Described horizontal scaling as a last choice for startups; corrected to a requirements-driven decision — answer Q4 — 2026-12-19 — Milestone 0, Section 0.1, Concept 3. Concept 4 Q6 subsequently demonstrates availability-driven reasoning.

## Resolved Misconceptions

- Poor performance at higher load with unchanged resources does not prove poor scalability; learner explained that increasing servers from one to four restored acceptable response time under four times the workload — reinforcement answer — 2026-12-19 (checkpoint review) — Milestone 0, Section 0.1, Concept 2.

## Completed Understanding Checks

- Concept 1 — 4/4, passed (2026-12-14).
- Concept 2 — 3.5/4 initially (2026-12-15); follow-up reinforcement passed before Concept 3.
- Concept 3 — 4.5/5, passed with correction (2026-12-19).
- Concept 4 — 5/6 (2026-12-19); Q1, Q2, Q3, Q6 correct; Q4 and Q5 partial. Lesson delivered, final verification pending targeted reinforcement.

## Assignment History

No milestone assignment has been submitted or graded in the restarted run.

## Current Assignment Status

No active milestone assignment yet.

## Parking Lot

- At Milestone 25, explicitly teach why and when a standalone Search Service is justified instead of Course Service + PostgreSQL search. Begin from the simpler approach, identify concrete needs that motivate a separate Search boundary/OpenSearch, explain tradeoffs and when not to split, and teach OpenSearch from zero. This is a retained future teaching preference, not completed progress.

## Current Checkpoint

**Milestone 0 → Phase 1 — Architecture Fundamentals → Section 0.1 — Engineering problems and architecture pressures → Concept 4 — Horizontal scaling (reinforcement pending).**

Three of 15 working concepts verified (20%). Concept 4 taught and assessed but not fully verified. No section or milestone completed. No implementation work performed.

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

**Milestone 0 → Phase 1 → Section 0.1 → Concept 4 — Horizontal scaling (targeted reinforcement).**

Learner intends to resume 2026-12-20. Ask two questions before teaching anything new:
1. Four servers support 500 active students each. At 1,800 active students one fails. What is the remaining capacity and shortfall, and why does that not prove exactly 300 requests fail?
2. Four servers each process 1,000 requests/min and a shared database handles 2,000 queries/min (one query per request). What is the overall maximum request rate, why does a fifth application server not increase it, and what is one other reason scaling may not be proportional?

Once both corrections are demonstrated and the learner explicitly says `next`, teach **Concept 5 — Elasticity** with the six-part structure, understanding questions and transfer example. Do not move to Section 0.2 yet. No code or infrastructure work.

The master curriculum, repository, and project architecture decision history remain authoritative.

## Session Log

- **2026-12-12** — Curriculum documentation updated (clarified concept vs milestone replies, canonical copy of teaching preferences, evidence format, context loading map, §79.1 gap-fill microservice topics, §79.2 core path / pacing / cloud cost guardrails). **No learning progress changed.** Starting position remains Milestone 0, Section 0.1.

- **2026-12-19** — Checkpoint for restarted run: Concepts 1–3 verified; Concept 4 taught and assessed (5/6), targeted reinforcement pending on overload outcomes and non-proportional scaling. Learner chose to resume tomorrow. Recorded five-phase and 15-concept working plan in milestone status. No implementation or architecture decisions.

## Session Update Rule

At the end of every substantial learning/building session, update this file with newly demonstrated understanding, weak areas, checks/assignments, deferred topics, and one precise **Next Teaching Step**.
