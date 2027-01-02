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

**Learning status:** IN PROGRESS — Phase 1, Section 0.1; Concepts 1–9 verified; Concept 10 — Data consistency NOT STARTED. Week 1 (2027-01-01–07): 3/5 concepts fully verified (60%).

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

- Reliability vs time-based availability: fewer failures vs less downtime; shared software defects are not fixed by adding replicas; faster recovery improves availability without preventing the recurring fault; limited successful tests do not prove perfect production reliability, and workload/network/duplicate-request scenarios matter — Q1, Q3–Q5 — 2027-01-01 — Milestone 0, Section 0.1, Concept 8 (concept subsequently verified by final reinforcement).

- Reliability: MTBF 120/3 = 40 hours, MTTR 90/3 = 30 minutes = 0.5 hours, estimated availability 98.76%; incorrect seat bookings affect correctness-based availability even when the website is reachable; extra replicas with the same bug do not help — final reinforcement R1/R2 (2/2), completed after the 2027-01-01 save and before the 2027-01-02 lesson — Milestone 0, Section 0.1, Concept 8.
- Fault tolerance despite a component failure (restaurant with multiple chefs); continued service vs crash/restart; remaining capacity 3,000 RPS vs demand 3,500 RPS, shortfall 500 RPS and possible delays/failures; isolate notification failure from purchases and allow later notification delivery — Q1–Q4 — 2027-01-02 — Milestone 0, Section 0.1, Concept 9.
- Fault tolerance: uncertain payment outcome must not be inferred from enrollment; pending state and user communication until provider confirmation via webhook or periodic status query; graceful degradation isolates payment failure, preserves browsing/studying and blocks new purchases while payment is unavailable — final reinforcement R1/R2 (2/2) — 2027-01-02 — Milestone 0, Section 0.1, Concept 9. Idempotency keys and repeat-safe webhook processing explained as further refinements, not independently verified or implemented.

## Partially Understands

No outstanding concept-level partial understanding requiring mandatory reinforcement. Concepts 4, 5, 7, 8 and 9 initially had partial answers and subsequently passed reinforcement; their history is preserved below.

## Needs Reinforcement

No mandatory reinforcement pending. During later practical work revisit: elasticity can be manual or automatic; verify the whole system's capacity before pre-scaling; reduce capacity according to measured residual demand and safe draining; the average includes slow observations but can hide their distribution. For Availability, revisit time-based vs request-based measurement boundaries, planned maintenance exclusions, in-flight requests and failure-detection delay, secondary database update lag and safe primary recovery, and per-function availability targets during applicable implementation milestones. A 600 RPS capacity shortfall is not an exact failed-request count; this units refinement was reiterated after F2. For Fault tolerance, revisit durable notification work, idempotency keys on payment attempts where supported, repeat-safe webhook handling, actual detection/changeover disruption and failure limits. These refinements were explained, not separately re-tested; do not claim independent verification beyond the answers recorded.

## Misconceptions / Weak Areas

- Previously interpreted a 300-active-student capacity shortfall as exactly 300 failed requests — answer Q4 — 2026-12-19 — Milestone 0, Section 0.1, Concept 4; resolved by final reinforcement.
- Previously described horizontal scaling as a last choice for startups — answer Q4 — 2026-12-19 — Milestone 0, Section 0.1, Concept 3; Concept 4 Q6 demonstrated availability-driven selection.
- Initially offered only database-related causes of non-proportional horizontal scaling — reinforcement answer Q2.C — subsequent Concept 4 reinforcement; resolved by explaining uneven load distribution.
- Initially focused on adding resources during festival-sale scaling, omitted post-sale release and pre-event capacity verification — answer Q6 — 2026-12-28 — Milestone 0, Section 0.1, Concept 5; post-sale scale-in and cost reasoning verified by reinforcement, pre-event capacity verification explained and retained for practical work.
- Initially described elasticity as necessarily automatic; manual elasticity vs autoscaling clarified — answer Q1 — 2026-12-28 — Milestone 0, Section 0.1, Concept 5.
- Said averages do not take the slowest requests into account; clarified that averages include them but can obscure distribution — answer Q3 — 2026-12-29 — Milestone 0, Section 0.1, Concept 6. Core percentile interpretation and reason averages mislead demonstrated.

- Initially called the failed single database a bottleneck without performance evidence and gave only a vague investigation; later assumed 10% CPU ruled out bottlenecks — Concept 7 Q4, R1.A — 2026-12-31; resolved in R1.B/C and F1.
- Initially called 500 RPS the remaining capacity instead of the shortfall after a failure (3,000 remaining vs 3,500 demand); later reversed the comparison in wording despite correct arithmetic — Concept 7 Q5, R2.E — 2026-12-31; resolved in R2.A–D and F2.

- Concept 8 Q2 — formulas recalled but arithmetic and same-unit conversion not demonstrated; Q6 — treated reachability as the only possible availability measurement (excluded request-level correctness); both explained on 2027-01-01 and resolved by final reinforcement before Concept 9.

- Concept 9 Q5 — initially relied on existing purchase/enrollment check before retrying an uncertain payment; Q6 — initially omitted safe handling of failed payment processing. Resolved through pending-state/provider-status verification and isolating payment failure while disabling new purchases — 2027-01-02.

## Resolved Misconceptions

- Poor performance at higher load with unchanged resources does not prove poor scalability; learner explained that increasing servers from one to four restored acceptable response time under four times the workload — reinforcement answer — 2026-12-19 (checkpoint review) — Milestone 0, Section 0.1, Concept 2.

- Capacity shortfall does not imply exact request failures; user explained all requests may succeed with higher latency within their timeouts — final reinforcement answer Q1 — 2026-12-22 (checkpoint confirmed by continuation) — Milestone 0, Section 0.1, Concept 4.
- Non-proportional scaling can result from uneven load despite sufficient total capacity; learner explained overloaded replica and improved routing — final reinforcement answer Q2 — 2026-12-22 (checkpoint confirmed by continuation) — Milestone 0, Section 0.1, Concept 4.
- Horizontal scaling is a requirements-driven option even with enough single-instance capacity — banking transfer answer Q6 — 2026-12-19 — Milestone 0, Section 0.1, Concept 4.
- Elasticity must also release unnecessary resources after demand falls; learner identified over-provisioning cost and metric-driven scale-in — reinforcement answer — 2026-12-29 (checkpoint review) — Milestone 0, Section 0.1, Concept 5.

- Availability: low CPU alone does not rule out a database bottleneck; a saturated disk can cause slow responses. A single database can be a single point of failure regardless of its performance; secondary database and failover reasoning demonstrated — R1.B/C and F1 — 2026-12-31 — Milestone 0, Section 0.1, Concept 7.
- Availability capacity: remaining capacity 2,400 RPS is below demand 3,000 RPS; shortfall 600 RPS can cause delays or failures despite successful failover — R2.A–D and F2 — 2026-12-31 — Milestone 0, Section 0.1, Concept 7.

- Reliability: matching MTBF/MTTR units, correctly calculating availability and recognizing that incorrect bookings reduce correctness-based availability — final reinforcement 2/2, confirmed before Concept 9 on 2027-01-02 — Milestone 0, Section 0.1, Concept 8.
- Fault tolerance: enrollment absence cannot establish payment failure; retain pending status, check provider outcome, and do not allow new purchases during payment outage while unaffected features continue — final reinforcement 2/2 — 2027-01-02 — Milestone 0, Section 0.1, Concept 9.

## Completed Understanding Checks

- Concept 1 — 4/4, passed (2026-12-14).
- Concept 2 — 3.5/4 initially (2026-12-15); follow-up reinforcement passed before Concept 3.
- Concept 3 — 4.5/5, passed with correction (2026-12-19).
- Concept 4 — 5/6 (2026-12-19); Q1, Q2, Q3, Q6 correct; Q4 and Q5 partial. Initial reinforcement left Q1.C and Q2.C unresolved; final reinforcement 2/2 passed before Concept 5 (confirmed 2026-12-22).
- Concept 5 — 5.5/6 (2026-12-28); Q6 partial. Post-sale over-provisioning/cost and metric-driven scale-in reinforcement passed before Concept 6 (confirmed at 2026-12-29 checkpoint).
- Concept 6 — 6/6 (2026-12-29); passed, no further reinforcement required; minor average-latency wording correction explained.

- Concept 7 — 5/6 initial (Q4/Q5 partial; original reported 4.5/6 corrected to the sum 5/6); first reinforcement 7/8 (R1.A/R2.E partial); final reinforcement 2/2, passed (2026-12-31). No mandatory reinforcement pending.

- Concept 8 — initial 5/6 (2027-01-01): Q1, Q3, Q4, Q5 correct; Q2 and Q6 partial (0.5 each). Final reinforcement 2/2 passed after the 2027-01-01 checkpoint and before Concept 9 on 2027-01-02.

- Concept 9 — initial 5/6 (2027-01-02): Q1–Q4 correct; Q5/Q6 partial. Final reinforcement 2/2 passed (2027-01-02); no mandatory reinforcement pending. Learner authorized Git update upon passing.

## Assignment History

No milestone assignment has been submitted or graded in the restarted run.

## Current Assignment Status

No active milestone assignment yet.

## Parking Lot

- At Milestone 25, explicitly teach why and when a standalone Search Service is justified instead of Course Service + PostgreSQL search. Begin from the simpler approach, identify concrete needs that motivate a separate Search boundary/OpenSearch, explain tradeoffs and when not to split, and teach OpenSearch from zero. This is a retained future teaching preference, not completed progress.

## Current Checkpoint

**Milestone 0 → Phase 1 — Architecture Fundamentals → Section 0.1 — Engineering problems and architecture pressures → Concept 10 — Data consistency (not started).**

Nine of 15 working concepts verified (60%). Week 1 target: 3/5 verified (60%; Availability, Reliability, Fault tolerance), two remaining (Data consistency, Security) as of 2027-01-02, Week 1 Day 2. No section or milestone completed. No implementation, performance tests, scaling experiments or architecture decisions performed. The new continuous practical verification requirement is a future implementation obligation, not completed work.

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

### Plain-English, revision-friendly and interview-ready teaching (learner requirement, 2027-01-01)

- Use easy, everyday English and short sentences throughout the explanation, not only in the summary. Start with a clear, memorable definition in simple words; define every unfamiliar term before using it.
- Keep the existing six-part concept structure and depth-first teaching rules. Present one idea at a time, using small familiar real-life examples and concrete examples from this project. Explain why it matters, how it works and what goes wrong; avoid unnecessarily complex wording, oversized diagrams, repetitive prose and decorative UI. Add detail where it genuinely helps understanding, not for length.
- Provide a compact, standalone revision-notes section for each concept that can be copied into personal notes and understood months later: simple definition, key points, one memorable example, relevant formulas/units and distinctions, common mistake or practical implication, and a one- or two-sentence interview-ready explanation. Use simple comparison tables only when helpful. Explain every calculation step and keep units consistent.
- Teach for durable understanding and interview/system-design transfer, not memorization alone. Keep the existing understanding questions, honest grading, targeted reinforcement, practical verification and explicit `next` gate. Simpler language must not remove technical depth, mandatory topics or engineering requirements.


**Transfer question (addition):** where it fits, end an architecture concept with one short question applying the same reasoning to a different system (e.g. food delivery, banking, ticket booking), to check the principle and not only this project's answer.

## Next Teaching Step

**Milestone 0 → Phase 1 → Section 0.1 → Concept 10 — Data consistency (NOT STARTED).**

Concepts 1–9 verified; no mandatory reinforcement pending. When the learner explicitly says `next` or asks to start Data consistency, teach it from the beginning using the six-part structure and plain-English, revision-friendly, interview-ready teaching rules. Explain correct data according to business rules, related records and copies agreeing as required, simple examples of inconsistent payment/enrollment or duplicate seat assignment, why temporary differences can be acceptable for some operations but not others, and project implications/tradeoffs. Introduce unfamiliar terms before use; defer detailed distributed consistency mechanisms and service boundary decisions to their authoritative curriculum sections. Ask understanding questions including transfer to another system; verify and wait for explicit `next` before Concept 11 — Security.

Week 1 (2027-01-01–07): Availability, Reliability and Fault tolerance verified; Data consistency and Security not started. Suggested pacing remains Jan 3 rest/catch-up, Jan 4 Data consistency, Jan 5 Security, Jan 6 revision/reinforcement, Jan 7 weekly review/buffer. Dates are targets, not permission to skip prerequisites.

Retain the 15-concept Section 0.1 working plan. No code or infrastructure work before Milestone 0 completion. During future implementation, follow the master curriculum's **Continuous practical engineering verification** requirement: connect taught quality attributes to actual code, executed tests and reproducible evidence as soon as applicable; do not claim unrun tests passed.

The master curriculum, repository, and project architecture decision history remain authoritative.

## Session Log

- **2026-12-12** — Curriculum documentation updated (clarified concept vs milestone replies, canonical copy of teaching preferences, evidence format, context loading map, §79.1 gap-fill microservice topics, §79.2 core path / pacing / cloud cost guardrails). **No learning progress changed.** Starting position remains Milestone 0, Section 0.1.

- **2026-12-19** — Checkpoint for restarted run: Concepts 1–3 verified; Concept 4 taught and assessed (5/6), targeted reinforcement pending on overload outcomes and non-proportional scaling. Learner chose to resume tomorrow. Recorded five-phase and 15-concept working plan in milestone status. No implementation or architecture decisions.

- **2026-12-29** — Saved Concepts 4–6: horizontal scaling final reinforcement 2/2; elasticity 5.5/6 plus successful reinforcement; performance 6/6. Section 0.1 now 6/15 verified. Learner explicitly requested actual implementation-stage evaluation of scaling, performance and other engineering qualities. Added continuous practical engineering verification to the master curriculum without changing learning objectives, order, technology stack or project scope. No implementation/testing has started. Next: Concept 7 — Availability.

- **2026-12-30** — Learner requested a weekly 10-month roadmap (2027-01-01–2027-10-31) and new-chat continuity; explicitly clarified Concept 7 NOT STARTED. Added `WEEKLY_ROADMAP_2027.md` and curriculum resume pointer. No new concept taught for credit or verified, no assignment, implementation, runtime test, or architecture decision; progress remains 6/15. Next: Week 1, Concept 7 — Availability from the beginning.

- **2026-12-31** — Availability taught and verified before official Week 1. Initial 5/6 (corrected score), first reinforcement 7/8, final reinforcement 2/2. Resolved bottleneck vs single point of failure, database redundancy/failover, remaining capacity vs spare/shortfall and low CPU vs disk saturation. Section 0.1: 7/15 (46.67%); Week 1: 1/5 (20%), four concepts remain. Learner requested stopping today and saving Git checkpoint; next Concept 8 — Reliability NOT STARTED. No milestone assignment, implementation, runtime test or project-specific architecture decision. Weekly roadmap dates and scope unchanged.

- **2027-01-01** — Week 1 Day 1: Concept 8 Reliability taught, initial 5/6; Q2 calculation/unit conversion and Q6 measurement-boundary clarification pending verification. Learner requested stopping today, doing Concept 9 tomorrow, saving progress and improving teaching language/definitions/examples/notes for long-term revision and interviews. Added permanent plain-English revision-friendly teaching requirements to the curriculum and mirrored them here; no learning scope/order/gates changed. Verified progress remains 7/15 (46.67%), Week 1 1/5 (20%). No implementation, tests, assignment or project-specific ADR. Next: two targeted Reliability questions, then Fault tolerance only after verified answers and explicit next. Weekly roadmap targets unchanged.

- **2027-01-02** — Saved Reliability final reinforcement 2/2 (answered after Jan 1 save, confirmed before today's lesson) and Fault tolerance initial 5/6 + final reinforcement 2/2. Concepts 1–9 verified, Section 0.1 9/15 (60%); Week 1 3/5 (60%). Learner demonstrated pending payment and provider-status verification, notification fault isolation and graceful degradation. No mandatory reinforcement; idempotency keys/repeat-safe webhooks and durable notification delivery remain future implementation topics, not verified practical work. Learner reiterated that payment mechanisms must be implemented and tested in the actual project, not taught as theory alone; existing curriculum mandates payment lifecycle, webhook verification, idempotency, scheduled reconciliation and practical engineering verification. No architecture decision, code, test or assignment. Next Concept 10 — Data consistency NOT STARTED. Weekly roadmap unchanged.

## Session Update Rule

At the end of every substantial learning/building session, update this file with newly demonstrated understanding, weak areas, checks/assignments, deferred topics, and one precise **Next Teaching Step**.
