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

**Learning status:** NOT STARTED — restart baseline.

## Reset Record

On **2026-12-03**, the learner requested to restart from the very beginning **without changing the master curriculum**. Previous teaching progress, understanding checks, misconceptions, and milestones are no longer credited as progress in the new run. They remain recoverable from Git history but should not influence progression unless newly demonstrated.

This is a reset of curriculum tracking, not an assertion that the learner has no prior knowledge.

## Understands

_Entry format:_ `- <concept> — <evidence type> — <YYYY-MM-DD> — Milestone N, Section N.x` (see curriculum: *Evidence format for understanding entries*).

No curriculum concepts have been re-verified since the restart.

## Partially Understands

Not assessed in the restarted run.

## Needs Reinforcement

To be established from the learner's new responses. Do not infer weaknesses solely from the previous run.

## Misconceptions / Weak Areas

None recorded in the restarted run.

## Resolved Misconceptions

None recorded in the restarted run.

## Completed Understanding Checks

None in the restarted run.

## Assignment History

No milestone assignment has been submitted or graded in the restarted run.

## Current Assignment Status

No active milestone assignment yet.

## Parking Lot

- At Milestone 25, explicitly teach why and when a standalone Search Service is justified instead of Course Service + PostgreSQL search. Begin from the simpler approach, identify concrete needs that motivate a separate Search boundary/OpenSearch, explain tradeoffs and when not to split, and teach OpenSearch from zero. This is a retained future teaching preference, not completed progress.

## Current Checkpoint

Sections **0.1 onward are pending** in the restarted run.

**Exact starting position:** **Milestone 0, Section 0.1 — Engineering problem / architecture pressures**.

No implementation work has been performed.

Do not presume any tool, framework, design term, or authentication concept has already been taught in the restarted run.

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

**Section 0.1 — Engineering problem / architecture pressures**, at the beginning of Milestone 0.

Begin with the real engineering problem of the collaborative learning platform. Introduce its user-facing needs and the pressures those needs create for architecture, without assuming existing knowledge. Teach one concept in depth and explain unfamiliar terms before relying on them. End with a few understanding questions and wait for the learner's answers and explicit `next` before introducing the next concept.

No code/infrastructure implementation yet. The master curriculum, repository, and project architecture decision history remain authoritative.

## Session Log

- **2026-12-12** — Curriculum documentation updated (clarified concept vs milestone replies, canonical copy of teaching preferences, evidence format, context loading map, §79.1 gap-fill microservice topics, §79.2 core path / pacing / cloud cost guardrails). **No learning progress changed.** Starting position remains Milestone 0, Section 0.1.

## Session Update Rule

At the end of every substantial learning/building session, update this file with newly demonstrated understanding, weak areas, checks/assignments, deferred topics, and one precise **Next Teaching Step**.
