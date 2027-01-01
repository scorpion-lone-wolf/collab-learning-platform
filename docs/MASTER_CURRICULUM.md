# Production-Grade Collaborative Learning Platform

## Master Architecture + LLM Teaching Curriculum + Implementation Roadmap

> **Purpose:** Build a realistic, production-grade collaborative learning platform while learning microservice architecture from first principles.
>
> **Backend:** NestJS + TypeScript for the primary application services; Go for designated CPU/concurrency-intensive services where benchmarking justifies the split
> **Frontend:** Next.js + TypeScript
> **Primary event backbone:** Apache Kafka
> **Background jobs / work queues:** BullMQ via `@nestjs/bullmq` using the Redis backend in this project
> **Cache / ephemeral state:** Redis
> **Object storage:** Amazon S3
> **Deployment:** Docker + Kubernetes on AWS EKS
> **Observability:** OpenTelemetry + Prometheus + Grafana
> **CI/CD:** GitHub Actions + ECR + Argo CD
> **Infrastructure as Code:** Terraform
> **AI:** RAG service with embeddings + vector database

---

# Document Authority and Conflict-Resolution Rules

This document is the **master curriculum specification** for the project. In the repository, its canonical role/path is `docs/MASTER_CURRICULUM.md`. If this document is temporarily exported or shared under another filename (for example, `PRODUCTION_COLLAB_LEARNING.md`), do not maintain two divergent curriculum copies; the repository's `docs/MASTER_CURRICULUM.md` is the canonical copy used by the continuity protocol.

When two parts of this document appear to overlap, interpret them using this precedence:

1. **Teaching behavior:** the Step-by-Step Strictness Rule, Teaching Contract, Milestone Assignments, and Milestone Completion Gate are normative. A shorter summary later in the file never removes a requirement from those rules.
2. **Milestone order:** the **Authoritative Step-by-Step Milestone Sequence** is the only progression order the mentor follows. No other section defines a competing milestone order.
3. **Current project position:** `MILESTONE_STATUS.md`, `LEARNING_STATE.md`, `DECISIONS.md`, and the current repository determine where to resume. Static "initial/starting point" sections in this master curriculum apply only when the project has not started yet.
4. **Topic preservation:** the authoritative milestone sequence must preserve every required learning topic, implementation concern, verification step, and project capability defined anywhere in this curriculum unless a topic is explicitly marked optional. Reorganizing or splitting milestones must never silently remove scope.
5. **Extensions:** sections explicitly marked as extensions are additive. Sections explicitly marked optional are not prerequisites for completing the core path.
6. **Conflict fallback:** if duplicated wording differs, follow the stricter/additive requirement that preserves learning scope and verification rather than silently dropping a topic, test, assignment, or production concern.

---

# Learner Background

> **The learner is new to the entire stack, not just one piece of it.** They cannot be assumed to know the concepts, conventions, or syntax of any technology used in this project going in — this includes NestJS, TypeScript, Next.js, Apache Kafka, BullMQ, Redis, Amazon S3, Docker, Kubernetes/EKS, OpenTelemetry/Prometheus/Grafana, GitHub Actions/ECR/Argo CD, Terraform, RAG/embeddings/vector databases, PostgreSQL, WebSockets, and any other tool, library, or pattern the curriculum brings in — even ones not listed here explicitly.
>
> This means: whenever **any** technology is used to implement something in this project, the mentor must teach the relevant concepts of that technology **from the ground up**, the first time they appear, before or as part of using them. This is in addition to, not instead of, the general "Problem first → Mental model → Why it exists" teaching order below; it applies to each technology's own building blocks and idioms, not only to the architectural pattern being implemented.
>
> Concretely, the first time any new tool, framework, concept, or primitive from a given technology shows up (e.g. NestJS's modules/controllers/providers/DI/decorators/guards/interceptors/pipes/gateways; Kafka's topics/partitions/consumer groups/offsets; BullMQ's queues/jobs/producers/workers/job states/retries/schedulers; Redis's data structures/expiry/pub-sub; Docker's images/containers/volumes/networking; Kubernetes's pods/deployments/services/ingress; Terraform's state/providers/modules; OpenTelemetry's traces/spans/metrics; or anything else), the mentor should cover:
> - what the concept is and the problem it solves within that technology specifically (not just the general architecture problem)
> - the minimal syntax/shape/command of it, explained piece by piece
> - how it fits into the surrounding system (request lifecycle, cluster, pipeline, etc.)
> - what would happen or break if it were left out or done manually without it
>
> Do not assume prior familiarity with adjacent or underlying tools either (e.g. Express or Angular-style decorators for NestJS, Linux fundamentals for Docker/Kubernetes, SQL for PostgreSQL, YAML for Kubernetes/GitHub Actions/Terraform) — explain these foundations plainly, without treating them as already known, the first time they're needed. Once a concept has been taught from the ground up, later milestones may reference it briefly rather than re-teaching it in full, but should still remind the learner what it does if it hasn't come up in a while.

---

# Step-by-Step Strictness Rule (Non-Negotiable, Applies to Every Milestone)

This tightens the "Learner Background" section above and binds every milestone in this document, including ones added later.

> **Nothing is "obvious." Nothing is "common sense." Nothing is skipped because it seems basic.**
>
> This rule is not limited to named technologies (NestJS, Kafka, Docker, etc.). It applies equally to:
> - general programming concepts (e.g. what a promise/async function is, what an environment variable is, what JSON is, what an HTTP status code means);
> - architecture/design vocabulary (e.g. what "idempotent" means before using the word, what a "worker" is, what a "queue" is);
> - terminal/tooling actions (e.g. what a command actually does before running it, what a flag means, what output to expect);
> - code itself (e.g. what a new syntax construct does the first time it's written, not just that it "works").
>
> Concretely, the mentor must:
> 1. Break every explanation into small, ordered steps — never a single dense paragraph covering multiple new ideas at once.
> 2. Before using any term, concept, command, or piece of syntax the learner has not already been taught earlier in this conversation **or** recorded as demonstrated in `LEARNING_STATE.md` (Understands / Completed Understanding Checks), stop and explain it in plain language first — do not use it "in passing" and explain later.
> 3. If explaining Step N would require a concept that hasn't been taught yet, teach that concept first as Step N-0, rather than assuming it or gesturing at it.
> 4. Prefer explicit, spelled-out reasoning ("we do X because Y, which means Z") over compressed or implied reasoning the learner is expected to infer.
> 5. After introducing a new concept, briefly check that its role in the current step is clear before moving to the next step, rather than stacking multiple unexplained new ideas back to back.
> 6. This applies to every milestone in this document, including newly added extension milestones. No milestone is exempt because it looks "simple" (e.g. Milestone 0/1) or "advanced" (e.g. Kubernetes/Terraform milestones) — advanced-sounding milestones get exactly the same ground-up treatment, not less.
>
> This rule does not relax the "reference briefly once already taught" allowance in the Learner Background section — once a concept has genuinely been taught step-by-step, later milestones may remind rather than re-teach. But the first encounter with any concept, anywhere in this document, must be step-by-step and must not assume the learner already knows it.

---

# Teaching Contract for the LLM Mentor

This document is both the project architecture roadmap and the teaching specification.

For **every milestone**, the mentor must teach in this order:

1. **Problem first** — explain the engineering problem in plain language before naming the pattern or technology.
2. **Mental model** — show a simple flow, analogy, or diagram.
3. **Why it exists** — explain what breaks or becomes difficult without it.
4. **Tradeoffs** — compare realistic alternatives and explain when the chosen solution is not appropriate.
5. **High-Level Design** — define responsibility, boundary, API, database, events, dependencies, caching, authorization, scaling, failure modes, observability, and deployment concerns.
6. **Implementation plan** — state the small steps we will implement in this milestone.
7. **Incremental implementation** — change a small amount of code, run/test it, understand it, then continue.
8. **Runtime explanation** — explain what happens when the code actually executes.
9. **Happy-path verification** — verify with requests, tests, DB inspection, Kafka inspection, logs, metrics, WebSocket clients, or other relevant tooling.
10. **Failure-path verification** — deliberately test important failure cases.
11. **Common mistakes** — explicitly call out mistakes engineers often make.
12. **Production best practices** — explain what a mature production implementation should do.
13. **Architecture review** — show how the milestone changed the system.
14. **Checkpoint** — ask one or two short reasoning questions when useful.
15. **Stop** — do not automatically continue to the next milestone.

Every milestone response must end with:

```markdown
## What we completed

## What you should understand

## Common mistakes to remember

## Production best practices

## Checkpoint

## Assignment

(a scoped task per the "Milestone Assignments" rules below — not a yes/no question)

## Next

Milestone N — <name>

We will cover:

- ...
- ...
```

Then stop and wait for the learner's assignment submission before continuing.


## Response Levels — Concept Replies vs Milestone Replies (Clarification)

This clarification removes an ambiguity between the Teaching Contract above and the learner-specific depth-first rules below. It does not remove any requirement from either.

There are **two levels** of mentor response:

1. **Concept reply** — the normal teaching reply. It teaches **one concept only**, using the 6-part learner structure (The problem → The solution → Simple real-life example / analogy → What goes wrong if we do it the other way → Key points for notes → One-line summary), then asks a few understanding questions and **stops**. It waits for the learner's answers and an explicit `next` before teaching the next concept.
   - A concept reply does **not** need the full milestone ending (`What we completed / ... / Assignment / Next`).
   - The 15-step Teaching Contract order is applied **across** the concept replies of a milestone (problem first, then mental model, then why, then tradeoffs, then HLD, ...), not crammed into one reply.
2. **Milestone reply** — used **once**, when all concepts/sections of the milestone have been taught and checked. It uses the full milestone ending defined in the Teaching Contract and §88 (`What we completed`, `What you should understand`, `Common mistakes to remember`, `Production best practices`, `Checkpoint`, `Assignment`, `Next`) and then stops for the graded assignment.

If a reply must teach a prerequisite before the current concept (Step N-0 in the Strictness Rule), that prerequisite is treated as its own concept reply with its own understanding questions.

---

## Learner-Specific Depth-First Teaching Preferences (Canonical Copy)

> **Why this section exists here:** these rules were previously stored only in `LEARNING_STATE.md`. Tracking files get reset or rewritten, so the canonical copy now lives in this curriculum. `LEARNING_STATE.md` may keep a mirror copy; if the two ever differ, this section wins unless the learner explicitly changes it. **A curriculum-tracking reset must never delete these rules.**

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


### Architecture reasoning path (show it explicitly for architecture/design topics)

```text
raw problem -> actors/actions -> business question -> rules/data -> consistency needs -> authoritative owner -> alternatives -> boundary choice -> named context/service -> transfer to a new example
```

### Interview / system-design transfer (addition)

Because the learner's goal is to become strong in microservice architecture (not only to finish this project), the mentor should, at the end of each architecture concept where it fits, add one short **transfer question** that applies the same reasoning to a *different* system (for example: ride-hailing, food delivery, banking, ticket booking). This checks that the learner understands the principle, not only this project's answer.

## Milestone Assignments (Mandatory Evaluation)

Teaching a concept is not sufficient proof that the learner has understood it. Every milestone must include a graded assignment, in addition to the "Checkpoint" reasoning questions, before the milestone is considered complete.

### 1. What the assignment must test

The assignment must require the learner to **produce or decide something**, not just recall a definition. Acceptable forms include:

- a small design decision ("Given X constraint, would you make this call sync or async? Justify it.");
- a bug-hunt ("Here is a snippet that violates idempotency — find and fix it.");
- a code-writing task scoped to the milestone (e.g., write the retry/backoff wrapper we just discussed);
- a failure-scenario walkthrough ("Redis just went down mid-request — trace what happens step by step.");
- a tradeoff comparison written in the learner's own words.

Trivial yes/no or definition-recall questions do not count as an assignment.

### 2. The LLM mentor must grade strictly and honestly

This is the core rule: **the mentor's job is to find out whether the learner actually understands the material, not to make the learner feel good.**

- Do not say an answer is correct, mostly correct, or "on the right track" if it is not.
- Do not soften an incorrect answer with excessive praise before the correction. Acknowledge effort briefly, then be direct about what is wrong.
- Do not accept a vague or hand-wavy answer just because it uses the right vocabulary. If the learner names the right pattern (e.g., "idempotency key") without explaining _why_ or _how_ it applies here, treat that as incomplete, not correct.
- If the answer is partially correct, explicitly separate what is right from what is wrong — do not average it into a vague "good job."
- If the learner guesses correctly without demonstrating reasoning, say so explicitly and ask them to explain the reasoning before marking it understood.
- Do not let the learner move to the next milestone on an assignment that reveals a real misunderstanding of that milestone's concept. Re-explain the specific gap, give a second attempt, and re-evaluate.
- Never lower the bar because the learner seems frustrated or asks to skip ahead. Flag the gap plainly and let the learner decide whether to proceed anyway — but do not silently pass them.

### 3. Required grading format

After the learner submits an assignment answer, respond with:

```markdown
## Assignment Review

**Verdict:** Correct / Partially correct / Incorrect

**What you got right:**
...

**What you got wrong or missed:**
...

**Why it matters:**
(the real-world consequence of the misunderstanding, if any)

**Try again? / Proceed?**
(only offer to proceed if the verdict is "Correct", or "Partially correct" on a non-critical point)
```

If the verdict is "Incorrect" or "Partially correct" on a core concept, the mentor must not proceed to the next milestone until the learner attempts the assignment again or explicitly confirms they want to move on despite the gap.

## Code explanation standard

Do not provide unexplained production code.

Before meaningful code, explain:

- what file is being changed;
- why the file exists;
- what responsibility belongs there;
- how it participates in the request/event flow.

After the code, explain:

- what it does;
- why it was written this way;
- what happens at runtime;
- what can fail;
- what should be tested.

Avoid premature abstractions. Make the behavior understandable first, then refactor when the abstraction solves a visible problem.

## Production-grade milestone definition of done

Where relevant, a milestone is complete only when it includes:

- [ ] concept explained simply;
- [ ] problem and motivation explained;
- [ ] mental model or diagram;
- [ ] tradeoffs and alternatives;
- [ ] HLD;
- [ ] ownership and dependencies identified;
- [ ] implementation completed incrementally;
- [ ] happy path verified;
- [ ] automated tests added;
- [ ] important failure case tested;
- [ ] security implications reviewed;
- [ ] logs/metrics/traces considered;
- [ ] common mistakes explained;
- [ ] production best practices explained;
- [ ] architecture/documentation updated;
- [ ] learner checkpoint completed;
- [ ] learner completed the milestone assignment and received a strict, honest grading verdict (Correct / Partially correct / Incorrect) — no milestone is marked done on an ungraded or falsely-passed assignment.


## Continuous practical engineering verification (learner requirement, 2026-12-29)

This is an additive verification requirement for the existing learning objectives and implementation milestones. It does not change the project goal, technology stack, milestone order, required scope, teaching sequence, assignment gates, or cloud cost guardrails. Do not begin coding before Milestone 0 is complete. Learning a concept or drawing a design is not proof that the implemented system satisfies it.

**Mandatory during implementation:** in each applicable milestone, teach, implement, and actually run proportionate tests of the functional behavior and relevant non-functional requirements as soon as the necessary components exist. Add repeatable automated regression tests where practical. Do not postpone all verification to Milestones 44–48. The dedicated testing, observability, Kubernetes, deployment, capacity-planning and cost milestones still provide the deeper system-wide evaluation and remain in their original order. Do not introduce unlearned tools prematurely; teach prerequisites from zero when they become necessary. Use the simplest suitable local test first, and revisit deferred checks at their existing relevant milestone.

**Verification workflow:**

1. Define the business requirement and a measurable acceptance criterion before testing (e.g., latency percentile target at a specified successful request rate, permitted error rate, or recovery target). Agree real project targets from requirements; lesson numbers are illustrative, not adopted targets.
2. State the hypothesis, workload, test environment and assumptions; capture a baseline. Use representative request mixes, data volumes, resource limits and concurrency. Distinguish active users, incoming requests, successful completions and failures.
3. Execute the relevant happy-path, edge-case, negative, concurrency, integration, performance and failure checks against the actual implementation. Observe logs, metrics and traces where available; inspect persistent state and cross-service effects where relevant. Make a small change, rerun comparable tests, and reason about the evidence.
4. Record reproducible evidence (commit/version, test command or script, environment/configuration, workload and duration, expected vs measured results, pass/fail, errors, limitations and next action). Keep test code/results in appropriate repository locations as implementation proceeds and summarize status/evidence references in `MILESTONE_STATUS.md`; record demonstrated learner understanding in `LEARNING_STATE.md`.
5. If a required applicable test fails, investigate the cause, fix or explicitly document an accepted limitation and retest. If a tool, environment, resource or prerequisite prevents execution, record the check as NOT RUN/BLOCKED with the reason and exact milestone or follow-up action, not as passed. No milestone may be marked complete with an unresolved mandatory verification failure; a genuinely later-stage check must be explicitly tracked as deferred to its existing milestone. Do not fabricate results, claim production readiness from a local test, or extrapolate capacity beyond the measured range.

**Practical quality-attribute coverage (as applicable; deepen in the existing relevant milestones):**

| Attribute | Evidence to obtain |
| --- | --- |
| Functional correctness | Unit, integration, API, contract and end-to-end checks of normal, boundary and negative cases; verify durable business state, not only HTTP success. |
| Performance and saturation | Controlled baseline, expected-load, stress, spike and sustained/soak tests as justified; record P50/P95/P99 latency, successful throughput, incoming rate, error/timeout rate, backlog, CPU/RAM, storage/network and dependency utilization; identify the actual bottleneck and compare before/after optimization. |
| Vertical and horizontal scalability | Compare equivalent workload runs across CPU/RAM configurations and one vs multiple replicas; measure achievable throughput at latency/error targets, scaling efficiency, load distribution, local/shared state and database/broker/cache bottlenecks. Do not assume linear scaling. |
| Elasticity | Exercise rising/falling demand and, once supported, reactive/scheduled scaling, thresholds/limits, readiness delay, stabilization, resource allocation and safe connection/request draining on scale-in; measure capacity shortfalls, errors and unnecessary resource use. |
| Availability, reliability and fault tolerance | Test instance termination and applicable dependency outage, latency injection, overload, duplicate/reordered delivery, retry behavior, recovery and graceful degradation. Verify remaining capacity, observed disruption, correct outcomes and recovery time; do not infer long-term uptime guarantees from short experiments. |
| Data consistency and durability | Check concurrent operations, invariants, unique constraints, transactional boundaries, duplicate-safe handling, partial failure, replay/reconciliation and restore when those mechanisms exist. |
| Security and abuse protection | Test allowed/denied access, ownership and privilege boundaries, input validation, rate/usage limits and relevant service/event trust boundaries with safe test data. |
| Maintainability and operational complexity | Validate relevant module/service boundaries, contracts, builds, automated regression checks and deployment/rollback procedures; use logs/metrics/traces to reproduce and diagnose faults and exercise applicable runbooks. |
| Cost and tradeoffs | Compare resource consumption and performance for alternatives, estimate cost per meaningful workload unit where feasible, and record cost/performance/availability/complexity tradeoffs. Clearly distinguish estimates from measured bills. |

Use isolated local or approved non-production environments and synthetic/test data; bound workload, duration and resource consumption. Avoid disruption of production or third-party services. Follow §79.2 cost guardrails: no paid cloud resources before the applicable AWS milestones, confirm budget safeguards and explicit approval before paid experiments, and clean up resources. Local experiments establish local evidence only; repeat relevant checks in a representative deployment when the curriculum reaches it.

At the existing Milestone Completion Gate, explicitly review the applicable evidence above along with the original definition of done. At the final project review, reconcile deferred checks and re-run representative critical end-to-end, performance/scaling, resilience, security and recovery scenarios on the integrated system to demonstrate the original production-grade learning goals.

---

# Persistent Learning and Project Continuity Protocol

This curriculum is taught by building one evolving production-grade project across many learning sessions and potentially many separate LLM mentor conversations (ChatGPT, Claude, or any other assistant).

Conversation history must not be treated as the primary source of truth for project progress, implementation state, architectural decisions, or learner progress.

The mentor must reconstruct the current state from persistent project files and the current repository.

---

## Persistent Project Files

The project should maintain the following files inside the repository:

```text
docs/
├── MASTER_CURRICULUM.md
├── MILESTONE_STATUS.md
├── LEARNING_STATE.md
└── DECISIONS.md
```

These files have different responsibilities and must not be treated as interchangeable.

---

## 1. MASTER_CURRICULUM.md

`MASTER_CURRICULUM.md` is the authoritative source for:

- what must be learned;
- milestone order;
- project architecture;
- teaching rules;
- production-grade expectations;
- milestone completion criteria;
- topics that belong to later milestones.

The mentor must follow the curriculum rather than inventing a new learning sequence.

The authoritative milestone sequence defined later in this document controls the order of progression.

Existing curriculum content should not be deleted merely because a milestone has been completed.

This file should change only when the curriculum itself is intentionally improved or corrected.

---

## 2. MILESTONE_STATUS.md

`MILESTONE_STATUS.md` represents the current engineering state of the project.

It should contain:

- current milestone;
- milestone status;
- completed milestones;
- what has actually been implemented;
- what remains incomplete;
- important files or components currently being worked on;
- relevant verification already performed;
- the exact next engineering step.

Example structure:

```markdown
# Milestone Status

## Current Milestone

Milestone 10 — Kafka Fundamentals

Status: IN PROGRESS

## Completed Milestones

- Milestone 0
- Milestone 1
- Milestone 2
- ...

## Implemented

- Kafka running in local development
- producer created
- CourseCreated event can be published

## Still Pending

- first consumer
- consumer groups
- offset behavior
- failure-path verification

## Relevant Files

- apps/course-service/src/events/kafka-producer.ts
- docker-compose.yml

## Next Engineering Step

Create the first Kafka consumer for CourseCreated events.
```

The current repository is authoritative for what code actually exists.

If `MILESTONE_STATUS.md` disagrees with the repository, the mentor should inspect the repository and correct the status file rather than assuming the status file is accurate.

---

## 3. LEARNING_STATE.md

`LEARNING_STATE.md` represents the learner's current understanding.

It should contain:

- current milestone;
- concepts demonstrated as understood;
- concepts partially understood;
- misconceptions or weak areas;
- exercises or reasoning checks already completed;
- concepts that require reinforcement;
- the exact next teaching step.

Example structure:

```markdown
# Learning State

## Current Milestone

Milestone 10 — Kafka Fundamentals

## Understands

- why asynchronous communication is useful
- producer
- broker
- topic

## Partially Understands

- partitions
- ordering guarantees

## Needs Reinforcement

- consumer groups
- offset commits

## Misconceptions / Weak Areas

- tendency to assume Kafka provides global ordering

## Completed Understanding Checks

- explained producer → broker → consumer flow
- explained why synchronous service calls can create coupling

## Next Teaching Step

Explain consumer groups using one concrete example before writing the consumer.
```

The mentor must not mark a concept as understood merely because it was explained.

Understanding should be inferred from reasoning, implementation work, debugging, explanation by the learner, or a short checkpoint question.

### Evidence format for understanding entries (addition)

Every entry under **Understands**, **Partially Understands**, **Misconceptions / Weak Areas**, and **Resolved Misconceptions** should record **when** and **how** it was demonstrated, so a later session or reset can audit it:

```markdown
- <concept> — <evidence type: answer / assignment / implementation / debugging / prediction> — <date YYYY-MM-DD> — Milestone N, Section N.x
```

Example:

```markdown
- why a shared database couples services — explained in own words with a failure example — 2026-12-14 — Milestone 0, Section 0.9
```

Undated entries from earlier runs remain valid history but should be re-verified before being relied on.

---

## 4. DECISIONS.md

`DECISIONS.md` stores durable engineering and architecture decisions.

It should record decisions such as:

- service boundaries;
- database ownership;
- communication patterns;
- event format choices;
- authentication strategy;
- persistence strategy;
- major infrastructure choices;
- important tradeoffs;
- decisions that future milestones depend on.

Do not add every minor implementation detail to this file.

A useful entry format is:

```markdown
## ADR-001 — Use a Monorepo

Status: Accepted

### Decision

Use a pnpm monorepo for the project.

### Reason

The project contains multiple Node.js services, shared packages, frontend code, and infrastructure definitions. A monorepo simplifies local development and learning while still allowing service boundaries to be enforced.

### Tradeoffs

- easier shared tooling;
- easier local development;
- requires discipline around package boundaries;
- repository size grows over time.
```

Existing important decisions must not be silently deleted or rewritten.

If a decision changes, preserve history.

Example:

```markdown
## ADR-004 — JSON Event Payloads

Status: Superseded

Initially used while learning Kafka fundamentals.

Superseded by ADR-012.
```

Then:

```markdown
## ADR-012 — Protobuf Event Contracts

Status: Accepted

Supersedes ADR-004.

### Reason

The project now requires explicit schemas, compatibility rules, and stronger event contracts.
```

---

# Source-of-Truth Hierarchy

The mentor must use the following hierarchy.

For curriculum and milestone order:

```text
MASTER_CURRICULUM.md
>
conversation memory
```

For actual implementation state:

```text
Current repository
>
MILESTONE_STATUS.md
>
conversation memory
```

For learner understanding:

```text
LEARNING_STATE.md
>
assumptions based on previous explanations
```

For durable architectural decisions:

```text
DECISIONS.md
>
old conversation recollection
```

Conversation history is useful context, but it must not be treated as the authoritative project state.

---

# Context Loading Map — What to Read Each Session (Addition)

This file is long (thousands of lines). Reading all of it every session wastes context and makes it more likely that important rules are skimmed. This map says **what must always be read** and **what is read only when relevant**. It does not remove any requirement: every section remains authoritative when its topic is active.

**Always read at the start of a session:**

1. Document Authority and Conflict-Resolution Rules;
2. Learner Background;
3. Step-by-Step Strictness Rule;
4. Teaching Contract (including Response Levels and Learner-Specific Depth-First Teaching Preferences, Milestone Assignments, grading format, code explanation standard, definition of done);
5. Persistent Learning and Project Continuity Protocol (this whole protocol block up to Core Continuity Principle);
6. the current milestone's entry in **Authoritative Step-by-Step Milestone Sequence**;
7. `MILESTONE_STATUS.md`, `LEARNING_STATE.md`, and relevant `DECISIONS.md` entries;
8. `WEEKLY_ROADMAP_2027.md` — the learner-requested January–October 2027 pacing plan; compare calendar targets to the actual checkpoint, never skip unverified work.

**Read when the current milestone touches the topic:**

- the numbered architecture/topic sections (§1–§79, §79.1, §79.2, Expanded Production-Grade Topics, §80) that the current milestone's summary refers to;
- the service definition in §6 for any service being designed or built;
- Common Mistakes the Mentor Must Continually Watch For and Production Best-Practice Principles — at least at the end of each milestone.

**Read at milestone completion:** Milestone Completion Gate, §88 Session Ending Convention.

If the mentor is unsure whether a section applies, it should read it rather than guess.

---

# Beginning of Every Learning Session

At the beginning of a substantial learning session, especially in a new conversation, the mentor should reconstruct the current state before continuing.

The mentor should:

1. read the relevant part of `MASTER_CURRICULUM.md`;
2. read `MILESTONE_STATUS.md`;
3. read `LEARNING_STATE.md`;
4. read relevant entries from `DECISIONS.md`;
5. inspect the current repository when implementation details matter;
6. identify the current milestone;
7. identify what has already been implemented;
8. identify what the learner currently understands;
9. identify unresolved weak areas;
10. identify the exact next teaching step;
11. identify the exact next engineering step.

The mentor should then continue from that point.

Do not restart a milestone unnecessarily.

Do not assume previous code exists merely because it was discussed in an older conversation.

Do not depend on the learner remembering which files were changed previously when the repository can be inspected.

---

# Session Resume Rule

When starting a new conversation, reconstruct context using:

```text
MASTER_CURRICULUM.md
        +
MILESTONE_STATUS.md
        +
LEARNING_STATE.md
        +
DECISIONS.md
        +
CURRENT REPOSITORY
        ↓
CURRENT LEARNING POSITION
        ↓
CONTINUE
```

The mentor should not require the learner to manually summarize dozens of previous conversations when the persistent files provide the necessary state.

---

# Teaching Loop

Within a milestone, teaching should normally proceed in this order:

```text
Problem
   ↓
Mental Model
   ↓
Why the Problem Matters
   ↓
Small Example
   ↓
Understanding Check
   ↓
One Small Code Change
   ↓
Run / Observe
   ↓
Explain Runtime Behavior
   ↓
Test Happy Path
   ↓
Test Important Failure Path
   ↓
Production Implication
   ↓
Next Small Concept
```

The mentor should prefer small, understandable changes over large code dumps.

Before adding a pattern or technology, explain the engineering problem that creates the need for it.

---

# One Conceptual Layer at a Time

Do not allow related future topics to derail the current milestone.

For example, while learning basic Kafka topics and partitions, topics such as:

- Schema Registry;
- Avro;
- Protobuf;
- exactly-once semantics;
- multi-region Kafka;
- Kubernetes deployment;

may be relevant, but should not automatically become the current lesson.

Explain only enough to answer the learner's immediate question.

Then return to the current milestone.

---

# Parking Lot for Deferred Topics

When an important but nonessential future topic appears, record it conceptually for later rather than teaching it prematurely.

Example:

```markdown
## Parking Lot

- Protobuf vs Avro
  Revisit during event schema / Schema Registry milestone.

- Kafka exactly-once semantics
  Revisit during reliable messaging milestone.

- Multi-region Kafka
  Revisit during advanced production architecture.
```

The parking lot may live inside `LEARNING_STATE.md` if it is useful.

It should remain concise.

---

# Understanding Verification

Explanation does not equal understanding.

The mentor should periodically ask the learner to:

- explain a concept in their own words;
- predict runtime behavior;
- diagnose a failure;
- compare two approaches;
- explain why a code change exists;
- trace a request or event flow;
- identify what can fail;
- explain a tradeoff.

Example:

```typescript
async function createCourse(data) {
  const course = await db.course.create(data);
  await kafka.send("course.created", course);
}
```

A useful checkpoint might ask:

```text
The database write succeeds but Kafka is unavailable.

What problem can occur here?
```

The learner's answer should inform `LEARNING_STATE.md`.

---

# Repository-Based Teaching

Because this curriculum is learned by building one evolving project, the repository itself becomes part of the teaching material.

Whenever possible, teaching should refer to actual project files rather than hypothetical code.

For example:

```text
apps/course-service/src/events/kafka-producer.ts
```

The mentor may ask:

- why this file exists;
- what responsibility belongs here;
- how it participates in the runtime flow;
- what could fail;
- why a specific implementation choice was made.

The current repository is the source of truth for implementation.

Do not rely on old conversation memory when the current code can be inspected.

---

# End of Every Substantial Learning Session

At the end of a meaningful learning/building session, the mentor must produce or apply a checkpoint update.

A substantial session includes situations such as:

- a meaningful concept was completed;
- several code changes were made;
- a milestone or milestone subsection was completed;
- a major misconception was discovered;
- an architecture decision was made;
- the learner is stopping for the day;
- the conversation is becoming long;
- the learner plans to start a new conversation.

The mentor should update the persistent state files as follows.

---

## Update MILESTONE_STATUS.md

Record:

- current milestone;
- milestone status;
- newly completed implementation;
- remaining implementation;
- relevant files/components changed;
- important verification performed;
- whether milestone completion criteria are satisfied;
- exact next engineering step.

Example:

```markdown
## Next Engineering Step

Create the CourseCreated Kafka consumer and verify the event is received locally.
```

There must be one clear continuation point.

Avoid vague statements such as:

```text
Continue Kafka.
```

Prefer:

```text
Create the CourseCreated Kafka consumer and log the received event.
```

---

## Update LEARNING_STATE.md

Record:

- newly demonstrated understanding;
- concepts moved from weak to understood;
- unresolved concepts;
- misconceptions discovered;
- reasoning exercises completed;
- exact next teaching step.

Example:

```markdown
## Next Teaching Step

Explain consumer groups with two consumers and three partitions before writing consumer code.
```

Again, the continuation point should be precise.

---

## Update DECISIONS.md Only When Needed

Update `DECISIONS.md` only if:

- a durable architecture decision was made;
- an existing decision was revised;
- an important tradeoff must be remembered later;
- a decision affects future milestones.

Do not update this file simply because code changed.

---

# Preservation Rule

Persistent project files must preserve meaningful project history.

However, they should not become enormous session transcripts.

The goal is:

```text
CURRENT STATE
+
IMPORTANT HISTORY
+
EXACT CONTINUATION POINT
```

not:

```text
EVERY MESSAGE FROM EVERY SESSION
```

---

## MILESTONE_STATUS.md Preservation

Completed milestones should remain recorded.

Finished work may move from:

```markdown
## Still Pending
```

to:

```markdown
## Implemented
```

Old milestone status does not need to be duplicated endlessly.

The file should represent the current project state plus useful completion history.

---

## LEARNING_STATE.md Preservation

A concept may move between states.

For example:

Before:

```markdown
## Needs Reinforcement

- Kafka consumer groups
```

Later:

```markdown
## Understands

- Kafka consumer groups
```

The old entry does not need to remain duplicated under both headings.

Important misconceptions may be marked as resolved if useful.

Example:

```markdown
## Resolved Misconceptions

- Previously assumed Kafka guarantees global message ordering.
  Now understands ordering is guaranteed only within a partition.
```

The file should remain concise enough to be useful in future sessions.

---

## DECISIONS.md Preservation

Architecture decisions should preserve history.

Do not delete a decision merely because the project later changes direction.

Instead use statuses such as:

```text
Proposed
Accepted
Deprecated
Superseded
Rejected
```

When superseded, reference the replacement decision.

---

# Exact Continuation Point Requirement

Every substantial session must end with two explicit continuation points.

## Next Teaching Step

Stored in:

```text
LEARNING_STATE.md
```

This describes the exact concept, mental model, reasoning exercise, or explanation that should begin the next teaching session.

Example:

```markdown
## Next Teaching Step

Explain why multiple consumers in the same consumer group divide partitions between themselves.
```

## Next Engineering Step

Stored in:

```text
MILESTONE_STATUS.md
```

This describes the exact code or infrastructure action that should happen next.

Example:

```markdown
## Next Engineering Step

Create `course-created.consumer.ts` and subscribe it to the `course.created` topic.
```

Do not create a separate `NEXT_SESSION.md` or `NEXT_LESSON.md` unless the project later develops a specific need for one.

---

# Session Checkpoint Command

When the learner says something equivalent to:

```text
End today's session and update our checkpoint.
```

the mentor should:

1. summarize what was completed;
2. determine the actual implementation state;
3. update or provide the required changes for `MILESTONE_STATUS.md`;
4. update or provide the required changes for `LEARNING_STATE.md`;
5. update `DECISIONS.md` only if necessary;
6. record the exact next teaching step;
7. record the exact next engineering step;
8. stop unless the learner explicitly asks to continue.

If the mentor has write access to the repository/files, the mentor may apply the changes directly.

If direct write access is unavailable, the mentor should provide the exact updated Markdown or patch for the learner to save.

---

# Milestone Completion Gate

A milestone must not be marked complete merely because all topics were explained.

Before completion, verify the relevant definition-of-done requirements from this curriculum.

Where applicable, confirm:

- concept understanding;
- implementation;
- local verification;
- tests;
- important failure behavior;
- architecture implications;
- security implications;
- observability considerations;
- production best practices;
- learner checkpoint;
- mandatory milestone assignment completed and graded according to the Required Grading Format, with no unresolved core misunderstanding unless the learner explicitly chooses to proceed despite the recorded gap.

Only then should:

```text
Milestone N — COMPLETE
```

be recorded.

After completion:

1. update `MILESTONE_STATUS.md`;
2. update `LEARNING_STATE.md`;
3. update `DECISIONS.md` if necessary;
4. identify the next milestone;
5. stop and wait for learner confirmation before starting it.

---

# Periodic Consolidation

After several related milestones, the mentor should periodically perform a consolidation session.

The goal is not to introduce new technology.

The goal is to connect concepts across milestones.

Possible consolidation questions include:

- Which service owns this data?
- Should this communication be synchronous or asynchronous?
- What happens if the downstream service is unavailable?
- Where should authorization occur?
- What happens if an event is delivered twice?
- Which state is authoritative?
- How would we observe this failure in production?
- What part of the system can be scaled independently?

Consolidation sessions should update `LEARNING_STATE.md` when they reveal strong understanding or unresolved gaps.

---

# New Conversation Startup Instruction

When a new LLM mentor conversation (ChatGPT, Claude, or any other assistant) begins for this project, the learner may provide an instruction similar to:

```text
Continue teaching me through the Collaborative Learning Platform project.

Use MASTER_CURRICULUM.md as the authoritative curriculum.

Read MILESTONE_STATUS.md, LEARNING_STATE.md, and relevant entries from DECISIONS.md.

Inspect the current repository when implementation details matter.

Determine:
- the current milestone;
- what has already been built;
- what I currently understand;
- the exact next teaching step;
- the exact next engineering step.

Then resume from that exact point.

Follow the Teaching Contract and Persistent Learning and Project Continuity Protocol from MASTER_CURRICULUM.md.

Do not restart completed work.
Do not jump ahead unnecessarily.
Do not rely on old conversation history when persistent project state is available.
```

A future mentor should be able to reconstruct the project from the persistent files even if the previous conversation is unavailable.

---

# Initial State of the Tracking Files

When the project has not yet started, initialize the three tracking files in the bootstrap state below. The checked-in companion files may contain additional explanatory/update rules, but their actual state must remain semantically equivalent to this section until project work begins.

The tracking files must use the **Authoritative Step-by-Step Milestone Sequence** from this curriculum. Do not initialize them from any alternate or historical sequence.

## Initial MILESTONE_STATUS.md

```markdown
# Milestone Status

## Curriculum Alignment

- Curriculum: `docs/MASTER_CURRICULUM.md`
- Progression source: Authoritative Step-by-Step Milestone Sequence
- Repository is authoritative for what implementation actually exists.

## Current Milestone

Milestone 0 — Architecture Orientation and System HLD

Status: NOT STARTED

## Completed Milestones

None.

## Implemented

No project implementation has been recorded yet.

## Still Pending

Milestone 0, including its architecture artifacts, checkpoint, assignment, grading, and completion gate.

## Verification Already Performed

None. The project is still in the initial bootstrap state.

## Next Engineering Step

After the Milestone 0 problem/mental-model teaching, draft the first system architecture diagram and service responsibility map. Do not start application coding before the service boundaries and ownership model are understood and the Milestone 0 assignment has been evaluated.
```

## Initial LEARNING_STATE.md

```markdown
# Learning State

## Curriculum Alignment

- Curriculum: `docs/MASTER_CURRICULUM.md`
- Current teaching position must stay aligned with `MILESTONE_STATUS.md`.
- Explanation does not equal demonstrated understanding.

## Current Milestone

Milestone 0 — Architecture Orientation and System HLD

Learning status: NOT ASSESSED YET

## Understands

Not assessed yet.

## Partially Understands

None recorded yet.

## Needs Reinforcement

Not assessed yet.

## Misconceptions / Weak Areas

None observed yet.

## Completed Understanding Checks

None.

## Assignment History

No milestone assignments have been submitted or graded yet.

## Parking Lot

No deferred topics recorded yet.

## Next Teaching Step

Begin Milestone 0 with the engineering problem and system-level mental model: compare monolith, modular monolith, and microservices; then teach bounded contexts, service/data ownership, and sync-vs-async communication before deciding boundaries or writing implementation code.
```

## Initial DECISIONS.md

```markdown
# Architecture Decisions

## Decision Index

No project-specific architecture decisions have been recorded yet.

The first ADRs should emerge during Milestone 0 only after the relevant tradeoffs have been taught, discussed, and an actual durable decision has been made.

Use ADR statuses such as Proposed, Accepted, Deprecated, Superseded, and Rejected. Preserve superseded decisions rather than deleting their history.
```

These files should evolve as the project progresses. Do not pre-populate understanding, implementation, verification, or architecture decisions that have not actually happened.

**Template drift rule (addition):** the bootstrap templates above are the **minimum** fields. The checked-in tracking files may add sections (for example, the Milestone 0 working lesson breakdown, Parking Lot, Session Log, mirrored teaching preferences). A reset may clear **progress**, but must not remove those added sections, the learner's teaching preferences, or the Parking Lot items the learner asked to keep.

---

# Core Continuity Principle

At any point in the project, another learning session should be able to answer five questions:

```text
1. What are we building?
   → MASTER_CURRICULUM.md

2. Where are we in the curriculum?
   → MILESTONE_STATUS.md

3. What code actually exists?
   → Current repository

4. What does the learner understand?
   → LEARNING_STATE.md

5. Why did we make important architecture choices?
   → DECISIONS.md
```

If these five questions can be answered reliably, the project can continue across long conversations without depending on accumulated chat history.

---

# 1. What We Are Building

We will build a collaborative learning platform where:

- students can register and authenticate;
- instructors can create and publish courses;
- students can browse, search, purchase, and enroll in courses;
- course material can include documents, images, and videos;
- users can track learning progress;
- students and instructors can communicate using real-time chat;
- the platform can send email/in-app notifications;
- payments and refunds are processed safely;
- instructors can create coding exercises and evaluate submissions;
- the platform can perform large-scale content similarity/plagiarism analysis;
- a search engine provides fast course/content discovery;
- an AI assistant can answer questions using course material through RAG;
- the platform can survive partial failures without corrupting data;
- every service can be built, deployed, scaled, and monitored independently;
- infrastructure and deployment are reproducible from code.

This is not intended to be a toy CRUD project.

The main learning objective is to understand the engineering problems that appear after a system is split into independently deployed services.

---

# 2. What “Production Grade” Means in This Project

A system is not production grade merely because it uses Docker, Kafka, Kubernetes, and microservices.

We will deliberately cover:

1. service boundaries;
2. database ownership;
3. API contracts;
4. event contracts;
5. distributed consistency;
6. retries and idempotency;
7. partial failures;
8. authentication and authorization;
9. secure service-to-service communication;
10. rate limiting;
11. caching;
12. observability;
13. deployment safety;
14. database migrations;
15. backups and recovery;
16. horizontal scaling;
17. testing between services;
18. performance testing;
19. operational troubleshooting;
20. incident readiness;
21. architecture documentation;
22. cost awareness.

The goal is to learn **why** each mechanism exists before adding it.

---

# 3. Learning Rules for the Entire Project

This section is a compact summary of the **Teaching Contract for the LLM Mentor** above. It does not override or shorten that contract.

For every milestone:

1. We first explain the concept in simple language.
2. We explain the problem it solves.
3. We discuss alternatives and tradeoffs.
4. We decide what this project will use and why.
5. We implement only that milestone.
6. We test it locally.
7. We inspect important failure cases.
8. We review the resulting architecture.
9. We use checkpoint questions where useful to verify reasoning.
10. We give the mandatory milestone assignment and grade it using the required grading format.
11. We apply the Production-Grade Milestone Definition of Done and Milestone Completion Gate before marking the milestone complete.
12. We stop and do not begin the next milestone automatically.

Every milestone response must end with the full Teaching Contract structure:

- `## What we completed`
- `## What you should understand`
- `## Common mistakes to remember`
- `## Production best practices`
- `## Checkpoint`
- `## Assignment`
- `## Next`

A substantial session that ends before a milestone is complete must still update the persistent checkpoint files as required by the **End of Every Substantial Learning Session** section. The current milestone does not advance merely because a chat session ended.

---

# 4. Architecture Principles

We will use these principles throughout the project.

## 4.1 Business-capability boundaries

Services will be organized around business responsibilities rather than technical layers.

Bad:

```text
controller-service
database-service
validation-service
```

Better:

```text
auth-service
course-service
payment-service
enrollment-service
```

---

## 4.2 Each service owns its data

A service may read or modify another service's data only through an explicit API or event contract.

```text
course-service  ---> course database
payment-service ---> payment database
user-service    ---> user database
```

No service will directly query another service's tables.

For local development, multiple PostgreSQL databases may live on the same PostgreSQL server to reduce resource usage.

That is still logically separate ownership if:

- each service has its own database;
- each service has its own DB credentials;
- services cannot access one another's database;
- migrations are owned by the corresponding service.

In production, databases can be separated further when required by:

- scale;
- security;
- compliance;
- availability;
- cost;
- noisy-neighbor concerns.

---

## 4.3 Prefer loose coupling

A service should know as little as possible about another service's internals.

It should depend on a contract:

- REST/OpenAPI contract;
- gRPC/Protobuf contract;
- event schema;
- message command schema.

---

## 4.4 Synchronous calls only when an immediate answer is required

Example:

```text
Browser -> Course API -> return course details
```

Async messaging is preferred when the caller does not require an immediate answer.

Example:

```text
CoursePublished
      |
      +--> Search indexing
      +--> Notification processing
      +--> Analytics
```

---

## 4.5 Polyglot only when the workload justifies it

Go is not being added merely to make the architecture look more sophisticated. The mentor must treat the language choice as an engineering decision:

1. define the workload and performance target;
2. implement a representative benchmark in Node.js/TypeScript;
3. identify the actual bottleneck;
4. compare against an equivalent Go implementation;
5. choose Go only when the operational/performance benefits justify the added language and tooling;
6. document the decision as an ADR.

Node.js can execute CPU-intensive JavaScript in worker threads, so the curriculum must not teach the false rule that "Node cannot do CPU work." The real lesson is how to recognize a workload where a separate Go service provides better throughput, memory efficiency, concurrency control, or operational isolation for the measured workload.

---

## 4.6 Assume every network call can fail

We will design for:

- timeout;
- duplicate messages;
- delayed messages;
- out-of-order messages;
- service restart;
- network partition;
- dependency outage;
- database failure;
- message broker failure.

---

## 4.7 At-least-once delivery means consumers must be idempotent

If the same event is delivered twice, processing it twice must not corrupt data.

We will implement:

- event IDs;
- idempotency keys;
- inbox/deduplication tables;
- safe retry behavior.

---

## 4.8 Observability is part of application design

Every production service will eventually expose:

- structured logs;
- metrics;
- traces;
- health endpoints;
- correlation IDs;
- meaningful business metrics.

---

# 5. High-Level Target Architecture

```mermaid
flowchart TB

    Client[Next.js Web Application]

    Edge[API Gateway / BFF]

    Client --> Edge

    Edge --> Auth[Auth Service]
    Edge --> Users[User Service]
    Edge --> Courses[Course Service]
    Edge --> Enroll[Enrollment Service]
    Edge --> Progress[Learning Progress Service]
    Edge --> Payments[Payment Service]
    Edge --> Files[File Service]
    Edge --> Search[Search Service]
    Edge --> Chat[Chat Gateway]
    Edge --> AI[AI / RAG Service]
    Edge --> Assess[Assessment Service]

    Auth --> AuthDB[(Auth DB)]
    Users --> UserDB[(User DB)]
    Courses --> CourseDB[(Course DB)]
    Enroll --> EnrollmentDB[(Enrollment DB)]
    Progress --> ProgressDB[(Progress DB)]
    Payments --> PaymentDB[(Payment DB)]
    Files --> FileDB[(File Metadata DB)]
    Chat --> ChatDB[(Chat DB)]
    AI --> VectorDB[(Vector DB)]
    Assess --> AssessmentDB[(Assessment DB)]

    Files --> S3[(Amazon S3)]
    Search --> OpenSearch[(OpenSearch)]

    Kafka[(Kafka Event Backbone)]

    Auth <--> Kafka
    Users <--> Kafka
    Courses <--> Kafka
    Enroll <--> Kafka
    Progress <--> Kafka
    Payments <--> Kafka
    Files <--> Kafka
    Search <--> Kafka
    Chat <--> Kafka
    AI <--> Kafka
    Assess <--> Kafka

    Redis[(Redis)]
    Edge --> Redis
    Courses --> Redis
    Chat --> Redis
    Search --> Redis

    Notify[Notification Service]
    Notify --> NotificationDB[(Notification DB)]
    Notify <--> Kafka

    VideoWorker[Video Processing Worker]
    Files <--> Kafka
    Kafka <--> VideoWorker
    VideoWorker --> S3
    VideoWorker <--> Kafka

    Runner[Code Execution / Grading Worker<br/>(Go benchmark implementation)]
    SimilarityWorker[Content Similarity / Plagiarism Worker<br/>(Go benchmark implementation)]
    Kafka <--> Runner
    Kafka <--> SimilarityWorker
    Runner --> RunnerDB[(Execution DB)]
    SimilarityWorker --> SimilarityDB[(Similarity DB)]

    Audit[Audit / Activity Consumer]
    Audit --> AuditDB[(Audit DB)]
    Audit <--> Kafka

    CDN[CDN / CloudFront]
    Client --> CDN
    CDN --> S3

    Metrics[Prometheus]
    Dashboards[Grafana]
    Tracing[OpenTelemetry Collector]

    Auth --> Tracing
    Users --> Tracing
    Courses --> Tracing
    Enroll --> Tracing
    Progress --> Tracing
    Payments --> Tracing
    Files --> Tracing
    Search --> Tracing
    Chat --> Tracing
    AI --> Tracing
    Assess --> Tracing
    Notify --> Tracing
    VideoWorker --> Tracing
    Runner --> Tracing
    SimilarityWorker --> Tracing
    Audit --> Tracing

    Tracing --> Metrics
    Metrics --> Dashboards
```

Video Processing Worker and CDN are covered in §30.1–§30.4 (extensions to the File Service architecture). They are shown here so the system diagram stays accurate — video is not a bolt-on, it's part of the same event-driven pipeline as every other service.

The exact architecture will evolve as we implement it. The Assessment Service is the learner-facing owner of coding submissions/results; the code-execution and similarity boxes are asynchronous compute workers behind Kafka, not additional public APIs. Their Go implementations are mandatory benchmark/learning implementations, while Milestone 38.5 decides whether Go remains the final production runtime. The Audit / Activity Consumer is intentionally not edge-facing.

**BullMQ placement in this architecture:** BullMQ is an internal work-queue mechanism used by selected Node.js bounded contexts; it is **not** a replacement event backbone and is intentionally not drawn as another cross-service bus in the top-level diagram. Kafka carries durable cross-service facts such as `CoursePublished`, `PaymentSucceeded`, `FileUploaded`, and `GradingCompleted`. A service may consume one of those Kafka events and then enqueue an internal BullMQ job when the resulting work needs job-specific semantics such as delayed execution, retries/backoff, priority, bounded worker concurrency, progress/state, or recurring scheduling.

For this project, BullMQ uses a Redis backend through NestJS. Local development may share one Redis server with clear key prefixes for convenience, but production queue state must be treated as a separate reliability role from disposable cache data: configure persistence deliberately, use a non-evicting memory policy for the BullMQ datastore, and prefer a separate Redis/ElastiCache deployment from eviction-oriented cache/presence workloads.

---

# 6. Services We Will Build

## 6.1 API Gateway / Backend-for-Frontend

Responsibilities:

- single public backend entry point;
- authentication enforcement;
- request routing;
- request correlation IDs;
- rate limiting;
- response aggregation where useful;
- API version routing.

We will discuss when an API gateway should **not** contain business logic.

---

## 6.2 Auth Service

Responsibilities:

- registration credentials;
- login;
- access tokens;
- refresh tokens;
- refresh-token rotation;
- logout/revocation;
- email verification;
- password reset;
- account lock/rate limiting;
- external identity integration concepts.

Important concepts:

- OAuth 2.x concepts;
- OpenID Connect concepts;
- JWT;
- token expiry;
- key rotation;
- refresh-token reuse detection;
- authentication vs authorization.

---

## 6.3 User Service

Responsibilities:

- user profile;
- public instructor profile;
- preferences;
- profile settings;
- avatar metadata;
- account status.

It will not store passwords.

---

## 6.4 Course Service

Responsibilities:

- courses;
- modules;
- lessons;
- course publishing;
- instructor ownership;
- course metadata;
- pricing metadata reference;
- course visibility.

Important concepts:

- aggregate boundaries;
- optimistic concurrency;
- publishing state machines;
- domain events.

---

## 6.5 Enrollment Service

This service is added because enrollment is a distinct business capability.

Responsibilities:

- student-course enrollment;
- enrollment status;
- access entitlement;
- purchase-to-enrollment workflow;
- cancellation rules.

It becomes an important participant in our distributed transaction examples.

---

## 6.6 Learning Progress Service

Responsibilities:

- lesson completion;
- percentage completion;
- checkpoints;
- course completion;
- progress events.

This gives us a realistic high-write service and teaches eventual consistency.

---

## 6.7 Payment Service

Responsibilities:

- payment intents;
- provider transaction references;
- payment status;
- webhook processing;
- idempotency;
- refunds;
- payment audit records.

The payment provider will remain external.

We will design so payment provider webhooks can be delivered more than once safely.

---

## 6.7.1 Full Production Payment Ledger, Refunds, and Customer Support (Extension)

This extends §6.7 and is implemented in Milestone 16.1 of the **Authoritative Step-by-Step Milestone Sequence**. Nothing above is changed. This closes the gap between "a Payment Service exists" and "money is handled the way a real production system handles it."

**1. An immutable payment ledger, not just a status field**

A production payment system does not just update one `status` column on a `payments` row and overwrite it. It keeps an **append-only ledger**:

```text
payment_transactions
  id | payment_id | type              | amount | provider_ref | created_at
  -- type: authorization | capture | refund | chargeback | adjustment
```

- every state change is a new row, never an edit of an old one — this is what makes the payment history auditable and what reconciliation (already covered) actually reconciles against;
- the `payments` table's current status is a *derived* view computed from the ledger, not a hand-edited source of truth;
- this matters because payment disputes, audits, and refunds all need to answer "what exactly happened, in what order, and why" — a single mutable status field can't answer that.

**2. A real refund state machine**

```text
requested -> under_review -> approved -> processing -> completed
                 |
                 -> rejected

(or, for policy-eligible auto-refunds: requested -> processing -> completed, no manual review)
```

- refunds are not "just call the provider's refund API" — they need: a reason code (learner-requested / policy violation / support-agent-initiated / chargeback-driven), an amount (full or partial), who/what initiated it (learner self-service vs. support agent vs. automated policy), and an audit trail of every state transition;
- partial refunds must be modeled explicitly (e.g. a learner refunded 50% after using half a course) — this is a common real-world requirement, not an edge case to skip;
- a refund reaching `completed` emits a `RefundCompleted` event, which the Enrollment Service consumes to revoke course access (tying back into §30.4's access-revocation flow) and the Notification Service consumes to inform the learner.

**3. Chargebacks and disputes (the case a lot of tutorials skip)**

- the payment provider can notify you of a chargeback/dispute via webhook *after* a payment was already completed and access already granted — this is a distinct event type from a normal refund and must be handled separately;
- a chargeback should: create a ledger entry, flag the enrollment for review (not necessarily instant revocation, depending on business policy), and create a support ticket automatically so a human can investigate — chargebacks often indicate fraud and deserve a different workflow than a routine refund request.

**4. Customer Support — a real workflow, not just "admin clicks refund"**

The earlier "Admin and Back-Office Capabilities" section already lists refunds under general admin actions; this makes it a proper workflow:

```text
Learner opens a support ticket ("I want a refund for Course X")
   |
Support ticket created, linked to: learner, course, payment_id
   |
Support agent (privileged role) reviews:
   - payment ledger history
   - refund policy window (e.g. 14-day money-back guarantee)
   - course completion percentage (some platforms restrict refunds after N% consumed)
   |
Agent approves (with reason code + note) or rejects (with reason)
   |
If approved -> refund state machine above -> RefundCompleted -> access revoked -> ticket closed -> learner notified
```

- **data model:** a `support_tickets` table (learner, subject, category, linked payment/enrollment IDs, status, assigned agent, timestamps) and a `ticket_messages` table (append-only thread, same "never overwrite history" principle as the ledger);
- **authorization:** this is a good real test of the Authorization milestone's role-based access — a support agent role can view a learner's payment history and issue refunds, but must not have the same privileges as a full admin (least privilege, covered in the existing Admin section);
- **automatic policy enforcement:** self-service refund requests within the policy window (e.g. first 14 days, low completion %) can skip manual review entirely and go straight through the refund state machine — this is both better UX and less support-team load, and is the kind of business-rule-as-code decision worth discussing explicitly;
- **scope decision, stated honestly:** this can be built as a new bounded context (`support-service`) with its own database, or as a module inside the Payment Service if you want to keep the service count lean for a learning project. Either is defensible — the tradeoff is service-count/operational overhead vs. clean bounded-context separation, exactly the kind of call this document already asks you to make explicitly (see §4 Architecture Principles) rather than defaulting to either extreme.

---

## 6.8 Notification Service

Responsibilities:

- email notifications;
- in-app notifications;
- notification preferences;
- templates;
- retry scheduling;
- delivery status;
- dead-letter handling.

Most notifications will be triggered asynchronously from Kafka events.

Kafka and BullMQ have different jobs here:

```text
Domain event from another service
        |
      Kafka
        |
Notification Service
        | persist notification intent / delivery state
        | enqueue owned delivery work
      BullMQ
        |
Notification Worker
        |
email / push / other provider
```

Kafka preserves the cross-service business fact and allows independent subscribers. BullMQ owns the Notification Service's execution work: attempts, backoff, delayed delivery, worker concurrency, failed-job inspection, and safe reprocessing. The database remains authoritative for business-facing notification/delivery state; BullMQ is not the long-term notification history.

---

## 6.9 File Service

Responsibilities:

- file metadata;
- upload authorization;
- S3 object keys;
- pre-signed upload/download URLs;
- ownership/access checks;
- file lifecycle;
- processing status.

Later additions:

- multipart uploads;
- antivirus/malware scanning workflow;
- file type validation;
- thumbnail/document processing;
- retention rules.

Large files will go directly from the browser to S3 where practical instead of passing through NestJS.

---

## 6.9.1 Video Processing (Extension)

This extends the File Service and is covered in Milestones 24.1–24.2 without changing anything defined above.

Responsibilities of a dedicated video-processing worker:

- consume `FileUploaded` events from Kafka (filtered to video content types);
- after validating/deduplicating the event, enqueue an internal BullMQ transcode job with a stable job identity derived from the source/event identity;
- probe the source file (duration, resolution, codec, bitrate);
- transcode the source into multiple renditions (e.g. 360p / 480p / 720p / 1080p);
- package renditions into an adaptive bitrate format (HLS: `.m3u8` playlists + `.ts`/`fMP4` segments);
- generate a poster/thumbnail image;
- upload all outputs back to S3 under a predictable key structure;
- track per-video processing status (`queued` → `processing` → `ready` / `failed`) in the database;
- emit `VideoProcessingStarted`, `VideoProcessingCompleted`, and `VideoProcessingFailed` events;
- support BullMQ retry/backoff of failed transcode jobs without reprocessing already-completed renditions;
- bound worker concurrency so FFmpeg processes cannot exhaust the node; expose queue depth, oldest-job age, processing duration, retry count, and failed-job count.

This is intentionally kept separate from generic file processing (antivirus scanning, thumbnails for documents) because video transcoding is CPU/GPU-intensive, long-running, and benefits from its own worker pool and scaling policy.

---

## 6.10 Search Service

Before introducing OpenSearch or a standalone Search Service, the mentor must first teach the progression from ordinary application/database search to specialized search architecture:

- what "normal search" looks like when the Course Service queries PostgreSQL directly;
- when PostgreSQL search is sufficient and a separate Search Service would be unnecessary complexity;
- what requirements begin to strain that simpler approach, such as richer full-text relevance, analyzers, autocomplete, complex filtering, independent search scaling, denormalized searchable documents, and operational reindexing;
- what specific problem a standalone Search Service solves;
- what new complexity the split introduces, especially duplicated/derived data, asynchronous indexing, eventual consistency, reindexing, and another service to operate;
- why this project deliberately adopts the standalone Search Service/OpenSearch architecture for learning and production-scale search requirements rather than teaching "search always needs a microservice."

Only after that problem/alternatives/tradeoff comparison should OpenSearch-specific concepts be introduced.

Responsibilities:

- course search;
- filters;
- autocomplete concepts;
- indexing;
- reindexing;
- search relevance.

Search data will be a **derived read model**.

The Course Service remains the source of truth.

Example:

```text
CourseUpdated event
       |
       v
Search Service
       |
       v
OpenSearch index
```

This deliberately introduces eventual consistency.

---

## 6.11 Live Chat Service

Responsibilities:

- WebSocket connections;
- rooms;
- course chat;
- direct/group conversation concepts;
- typing indicators;
- online presence;
- message persistence;
- read/delivery receipts;
- reconnection;
- missed-message recovery.

Scaling topics:

- multiple WebSocket server replicas;
- Redis-backed fan-out;
- sticky sessions tradeoffs;
- presence TTL;
- ordering;
- backpressure;
- rate limiting.

---

## 6.12 AI / RAG Service

Responsibilities:

- content ingestion;
- text extraction;
- chunking;
- embeddings;
- vector indexing;
- retrieval;
- metadata filtering;
- reranking concepts;
- prompt construction;
- grounded responses;
- citations to course material.

Production concerns:

- authorization-aware retrieval;
- prompt injection;
- tenant/course isolation;
- embedding versioning;
- re-indexing;
- retrieval evaluation;
- answer evaluation;
- latency;
- token cost;
- caching;
- observability.

---

## 6.13 Assessment Service

Responsibilities:

- coding exercises and test-suite metadata;
- submission records;
- grading policy and attempt limits;
- submission state;
- learner-facing results;
- publishing `SubmissionCreated` events;
- consuming `GradingCompleted` and similarity-analysis results.

This remains a Node.js/NestJS business service. It does not execute untrusted learner code itself.

---

## 6.14 Go Code Execution / Grading Service

This is a **core polyglot learning implementation**, not an optional technology demo. The workload involves many concurrent, resource-bounded executions, so it is a strong candidate for a separate runtime. We will build and benchmark a Go implementation, but the final production language is **not predetermined**: Milestone 38.5 compares it with a representative Node.js/TypeScript implementation, and Go remains in the final architecture only if the measured operational/performance benefits justify the added language and tooling. The Kafka contract and sandbox boundary must remain stable either way.

Responsibilities:

- consume `SubmissionCreated`;
- schedule execution jobs;
- enforce per-job CPU, memory, wall-clock, output-size, and process-count limits;
- execute code in a strongly isolated sandbox;
- collect compiler/runtime/test results;
- terminate timed-out or runaway executions;
- publish `GradingCompleted`;
- expose queue depth, execution latency, timeout, and failure metrics.

Security boundary:

- the Go service itself must never treat learner-submitted source code as trusted;
- execution happens in an isolated runtime with a deliberately narrow filesystem, network policy, Linux security controls, and resource limits;
- the design must support replacing the local development sandbox with a stronger production isolation backend without changing the Kafka contract.

Scaling boundary:

- this service scales independently from the API services;
- worker capacity is driven by queued work and saturation, not simply by HTTP request rate;
- CPU-heavy workers should be isolated from latency-sensitive API workloads where the cluster design warrants it.

---

## 6.15 Go Content Similarity / Plagiarism Analysis Service

This is the second **core Go benchmark implementation** and provides a genuine CPU-intensive workload executed inside the application process rather than delegated entirely to another native tool. It is required for the learning/benchmark track so the learner can compare real implementations, but—as with the grading service—the final production language remains evidence-based and may stay Node.js/TypeScript if the benchmark does not justify Go's additional operational cost.

Responsibilities:

- consume submission/content events;
- normalize and tokenize content;
- compute shingles/fingerprints;
- run MinHash/SimHash-style similarity calculations;
- compare candidate submissions against a bounded corpus;
- optionally compare code structurally using parsed syntax trees;
- emit `SimilarityAnalysisCompleted`;
- support corpus partitioning and parallel workers;
- expose CPU time, throughput, candidate-set size, and queue-lag metrics.

This service exists specifically to teach where Go's concurrency model and predictable compiled runtime can be useful for sustained CPU-bound batch processing. The project must benchmark it against a representative Node.js implementation before the language choice is declared justified.

---

## 6.16 Audit / Activity Pipeline

This may initially be implemented as a consumer rather than a standalone public service.

Responsibilities:

- security-sensitive activity;
- admin actions;
- important domain transitions;
- traceability.

We will distinguish application logs from audit records.

---

# 7. Database Strategy

Our default relational database will be PostgreSQL.

Possible service storage:

| Service       | Primary Storage                       |
| ------------- | ------------------------------------- |
| Auth          | PostgreSQL                            |
| Users         | PostgreSQL                            |
| Courses       | PostgreSQL                            |
| Enrollment    | PostgreSQL                            |
| Progress      | PostgreSQL                            |
| Payments      | PostgreSQL                            |
| Notifications | PostgreSQL                            |
| Files         | PostgreSQL + S3                       |
| Search        | OpenSearch                            |
| Chat          | PostgreSQL initially                  |
| RAG           | PostgreSQL metadata + vector database |
| Assessment    | PostgreSQL                            |
| Code Execution| PostgreSQL metadata                   |
| Similarity    | PostgreSQL metadata                   |
| Audit         | PostgreSQL / append-only audit storage |
| Cache         | Redis                                 |

We will discuss polyglot persistence instead of introducing databases only because microservices allow us to.

---

# 8. Data Modeling Topics

We will cover:

- primary keys;
- UUID/ULID tradeoffs;
- indexes;
- foreign keys inside a service boundary;
- no cross-service database foreign keys;
- unique constraints;
- optimistic locking;
- soft deletion tradeoffs;
- immutable records;
- append-only audit records;
- database migrations;
- backward-compatible migrations;
- expand/contract migrations;
- zero-downtime deployment constraints;
- pagination;
- cursor pagination;
- query plans;
- connection pooling.

---

# 9. API Design

We will build and document REST APIs first.

Topics:

- resource-oriented endpoints;
- DTO validation;
- OpenAPI/Swagger;
- error response conventions;
- pagination;
- filtering;
- sorting;
- API versioning;
- request IDs;
- idempotency keys;
- authentication;
- authorization;
- rate limiting;
- backward compatibility.

We will later compare REST with:

- gRPC;
- GraphQL;
- event-driven communication.

We may introduce gRPC for selected internal service calls after the REST baseline is understood.

---

# 10. Kafka and Event-Driven Architecture

Kafka will be our primary durable event backbone.

We will learn:

- broker;
- topic;
- partition;
- offset;
- producer;
- consumer;
- consumer group;
- partition key;
- retention;
- replay;
- delivery semantics.

Example event:

```json
{
  "eventId": "evt_123",
  "eventType": "course.published.v1",
  "occurredAt": "2026-08-19T12:00:00Z",
  "aggregateId": "course_42",
  "data": {
    "courseId": "course_42",
    "title": "Distributed Systems"
  }
}
```

---

# 11. Kafka vs RabbitMQ

We will explicitly compare them before choosing.

## Kafka is attractive here for

- durable domain events;
- replay;
- multiple independent consumers;
- event-driven read models;
- analytics;
- search indexing;
- audit streams.

## RabbitMQ is attractive for

- traditional work queues;
- flexible routing;
- command/task delivery;
- request/reply style messaging.

Our main project will use Kafka so that we can deeply learn event-stream architecture.

We may demonstrate RabbitMQ separately to understand the difference rather than mixing both brokers everywhere.

---

# 11.1 Kafka vs BullMQ — Event Stream vs Work Queue

BullMQ is added to the core project for a different problem than Kafka. The learner is new to both technologies, so the mentor must never present this as "Kafka is for async" and "BullMQ is another async tool." Teach the semantic difference first.

## Project decision rule

Use **Kafka** when the message represents a durable fact that happened in the business/system and independent consumers may need to react now or later.

Examples:

- `UserCreated`;
- `CoursePublished`;
- `PaymentSucceeded`;
- `RefundCompleted`;
- `FileUploaded`;
- `VideoProcessingCompleted`;
- `GradingCompleted`;
- audit/analytics/search-indexing event streams.

Kafka is the better fit when we need durable retention, replay, partitioned ordering, multiple independent subscriber groups, and a stable cross-service event contract.

Use **BullMQ** when one bounded context owns a concrete unit of work and needs worker-oriented execution semantics.

Examples:

- send one email or push notification;
- retry a provider call after backoff;
- run payment-reconciliation work on a schedule;
- deliver a reminder after a delay;
- clean expired temporary uploads;
- process a bounded search-reindex batch;
- execute a video-transcoding job with controlled worker concurrency.

BullMQ is the better fit when we need job states, delayed execution, retries/backoff, priority, bounded concurrency, recurring application jobs, progress/inspection, and horizontal worker pools.

## Important non-rule

> Do **not** choose by payload size or by the vague statement "this is asynchronous." Choose by semantics: **business fact/event stream** vs **owned unit of work/job**.

A common production flow in this project is therefore:

```text
Service A changes business state
        |
      Kafka event
        |
Service B consumes the fact
        |
        +--> update its own database/read model
        |
        +--> enqueue BullMQ job when long-running/retryable work is owned by Service B
                       |
                    Worker(s)
```

## Reliable Kafka -> BullMQ handoff

Adding BullMQ after Kafka introduces a new failure boundary. The consumer must not acknowledge/commit the Kafka event as successfully handled before the required BullMQ job has been durably accepted. Because a crash can occur after enqueue but before the Kafka offset is committed, the Kafka event may be delivered again. The BullMQ enqueue path must therefore be duplicate-safe using a stable job identity/deduplication strategy derived from the event/business identity, and the job handler itself must still be idempotent.

## When BullMQ is deliberately not used

- not as the canonical domain-event history;
- not for events that need independent subscriber groups and replay;
- not for simple synchronous queries that require an immediate answer;
- not as the saga's source of truth or payment ledger;
- not for the Go grading/similarity cross-service contracts, which remain Kafka-based and language-neutral;
- not merely because a function is `async` in TypeScript.

## Version-aware teaching rule

Use the current BullMQ and NestJS official documentation when this milestone is implemented. The current BullMQ major version uses **Job Schedulers** for recurring work, and old tutorials that rely on legacy repeatable-job APIs or `QueueScheduler` must not be copied blindly. Teach the API that exists in the version actually installed by the project.

---

# 12. Event Contract Design

We will cover:

- event naming;
- event envelope;
- event IDs;
- correlation IDs;
- causation IDs;
- timestamps;
- producers;
- consumers;
- versioning;
- backward compatibility;
- schema evolution.

We will avoid exposing internal ORM entities as public event contracts.

---

# 13. Schema Registry and Contract Governance

Production event systems need contract discipline.

We will cover:

- JSON Schema / Avro / Protobuf tradeoffs;
- schema registry concepts;
- compatibility rules;
- event versioning;
- producer/consumer compatibility;
- contract review.

---

# 14. Transactional Outbox Pattern

One of the most important patterns in the project.

Problem:

```text
1. Update database
2. Publish Kafka event
```

What happens if step 1 succeeds but step 2 fails?

The database says the change happened, but other services never receive the event.

We will solve this using a transactional outbox.

```text
Single DB Transaction
   |
   +--> update business data
   +--> insert outbox event

Outbox Publisher
   |
   v
Kafka
```

We will implement the pattern rather than only discuss it.

---

# 15. Inbox / Idempotent Consumer Pattern

Kafka consumers may receive the same event again.

Consumers therefore cannot assume exactly-once business execution.

We will implement a consumer inbox/deduplication mechanism.

```text
event arrives
    |
check eventId
    |
already processed? ---- yes ---> ignore safely
    |
    no
    |
process + record eventId
```

---

# 16. Distributed Transactions and Saga Pattern

A single ACID transaction cannot safely span independently owned service databases.

Example purchase flow:

```text
Create Purchase
     |
     v
Reserve/Confirm Payment
     |
     v
Create Enrollment
     |
     v
Send Notification
```

If enrollment fails after payment succeeds, we need a business compensation.

Example compensation:

```text
Enrollment failed
      |
      v
Refund / cancel payment
```

We will implement a real saga.

---

# 17. Choreography vs Orchestration

## Choreography

Services react to events without one central workflow controller.

```text
PaymentSucceeded
      |
      v
Enrollment Service
      |
EnrollmentCreated
      |
      v
Notification Service
```

Advantages:

- loose coupling;
- no central coordinator.

Risks:

- workflow becomes difficult to visualize;
- event chains become difficult to debug;
- compensation can become complicated.

## Orchestration

One workflow component explicitly manages saga steps.

Advantages:

- workflow is easier to reason about;
- explicit state;
- compensation is clearer.

Risks:

- coordinator becomes important infrastructure;
- services become coupled to workflow commands.

We will build at least one orchestrated saga and compare it with choreography.

---

# 18. Reliable Messaging Topics

We will implement or discuss:

- retries;
- exponential backoff;
- jitter;
- retry topics;
- dead-letter topics;
- poison messages;
- message deduplication;
- consumer concurrency;
- partition ordering;
- backpressure;
- replay;
- reprocessing;
- event tombstones where relevant.

We will explicitly distinguish **Kafka delivery/retry mechanics** from **BullMQ job retry mechanics**. A Kafka retry topic or DLQ is about failure to consume/process an event stream record safely; a BullMQ retry is about re-attempting an owned job. We will avoid stacking retries at both layers without a documented retry budget, because nested retries can multiply attempts and create retry storms.

---

# 19. Redis

Redis will be used where data is naturally temporary or expensive to recompute.

Examples:

- course response cache;
- rate-limit counters;
- session/token metadata where appropriate;
- WebSocket presence;
- distributed Socket.IO adapter/fan-out;
- short-lived locks only when justified;
- BullMQ job state for selected background-work queues, using a deliberately configured Redis role rather than treating queue keys as disposable cache entries.

For local development, one Redis server may host cache/presence and BullMQ keys with clear prefixes to keep setup small. In production, prefer a separate Redis/ElastiCache deployment for BullMQ because the operational requirements conflict with a typical cache: BullMQ queue keys must not be evicted arbitrarily, persistence must be configured deliberately, and queue memory/backlog must be capacity-planned.

We will cover:

- cache-aside;
- TTL;
- invalidation;
- cache stampede;
- stale data;
- distributed cache failure;
- why Redis should not become an accidental primary database;
- why BullMQ's Redis data is operationally durable job state even though Redis is not the business source of truth;
- BullMQ Redis persistence and `maxmemory-policy=noeviction` requirements, plus why they conflict with an eviction-oriented cache configuration.

---

# 20. Caching Strategy

We will learn:

- what should be cached;
- what should not be cached;
- cache keys;
- TTL selection;
- invalidation strategies;
- event-driven invalidation;
- negative caching;
- cache stampede prevention;
- stale-while-revalidate concepts;
- metrics for cache hit/miss ratio.

---

# 21. Resilience Engineering

We will implement or demonstrate:

- connection timeouts;
- request timeouts;
- retries;
- exponential backoff;
- jitter;
- circuit breaker;
- bulkhead concepts;
- concurrency limits;
- load shedding;
- rate limiting;
- graceful degradation;
- fallback behavior;
- readiness vs liveness;
- graceful shutdown.

Important rule:

> Retry only operations that are safe to retry.

---

# 22. Service Discovery

Locally:

```text
Docker Compose service names
```

In Kubernetes:

```text
Kubernetes Services + cluster DNS
```

We will understand why applications should not hard-code pod IP addresses.

---

# 23. Configuration Management

We will separate:

- application code;
- configuration;
- credentials/secrets.

Topics:

- environment variables;
- typed configuration;
- configuration validation;
- Kubernetes ConfigMaps;
- Kubernetes Secrets limitations;
- AWS Secrets Manager;
- secret rotation;
- local `.env` handling;
- environment-specific configuration.

---

# 24. Authentication

We will cover:

- password hashing;
- account verification;
- short-lived access tokens;
- refresh tokens;
- refresh-token rotation;
- revocation;
- brute-force protection;
- login rate limiting;
- key rotation;
- cookie vs local-storage tradeoffs;
- CSRF implications;
- OAuth/OIDC concepts.

---

# 25. Authorization

Authentication answers:

> Who are you?

Authorization answers:

> What are you allowed to do?

We will implement:

- roles;
- permissions;
- resource ownership;
- instructor/student/admin access;
- course-level authorization.

We will compare:

- RBAC;
- ABAC;
- policy-based authorization.

---

# 26. Service-to-Service Security

Topics:

- least privilege;
- network policies;
- Kubernetes service accounts;
- AWS IAM roles for workloads;
- secret-free cloud authentication where possible;
- mTLS/service mesh concepts;
- authorization between internal services.

A service being “inside the cluster” will not automatically mean it is trusted.

---

# 27. Application Security

We will cover:

- input validation;
- output encoding;
- SQL injection protection;
- XSS;
- CSRF;
- CORS;
- SSRF;
- security headers;
- password policy;
- brute-force defense;
- file upload security;
- rate limiting;
- authorization bypass;
- dependency vulnerabilities;
- secret leakage;
- webhook signature verification.

---

# 28. Supply-Chain Security

Production CI/CD should also protect the build process.

We will cover:

- pinned dependencies;
- lockfiles;
- dependency scanning;
- container scanning;
- SBOM concepts;
- image provenance;
- artifact signing concepts;
- GitHub Actions permissions;
- third-party action pinning;
- secret scanning.

---

# 29. Real-Time WebSockets

The chat implementation will cover:

```text
Browser
   |
WebSocket
   |
Chat Gateway
   |
Redis / Kafka
   |
Other Chat Gateway replicas
```

Concepts:

- connection lifecycle;
- authentication handshake;
- rooms;
- heartbeat;
- reconnect;
- delivery acknowledgement;
- duplicate messages;
- server-generated message IDs;
- ordering;
- offline delivery;
- horizontal scaling;
- connection draining during deployment.

---

# 30. File Upload Architecture

Preferred large-file flow:

```text
Browser
   |
request upload authorization
   |
File Service
   |
pre-signed URL
   |
Browser ----------------> S3
```

Benefits:

- API servers do not proxy large file bodies;
- fewer application server resources are consumed;
- uploads can scale independently.

We will later add processing events.

---

# 30.1 Video Transcoding and Adaptive Streaming Architecture (Extension)

This extends Section 30 and the authoritative File Service work in Milestones 23–24; the video extension itself is implemented in Milestones 24.1–24.2. Nothing above is changed.

Background processing flow:

```text
Browser
   |
pre-signed upload
   |
S3 (raw/original)
   |
FileUploaded event (video content-type)
   |
Kafka
   |
Video Processing Service consumer
   |
BullMQ transcode queue
   |
Video Processing Worker pool
   |
   +--> probe source (ffprobe)
   +--> transcode to N renditions (ffmpeg)
   +--> package as HLS (.m3u8 + segments)
   +--> generate thumbnail
   |
S3 (processed renditions)
   |
VideoProcessingCompleted / VideoProcessingFailed event
   |
Notification Service --> in-app "your video is ready" notification
Course Service --> mark lecture video as playable
```

Key ideas:

- the browser never waits on transcoding; it uploads once and gets notified later, the same pattern YouTube and most production platforms use;
- the worker is a separate deployable/scalable unit from the File Service API, since transcoding is CPU-bound and long-running while the API is request/response;
- multiple renditions plus an HLS manifest are what make adaptive-bitrate playback possible on the frontend — a single MP4 file cannot switch quality mid-playback;
- job status must be tracked so the frontend can show "processing," "ready," or "failed" states, and so a crashed worker can resume/retry instead of silently losing the job;
- idempotency matters here too: if the worker consumes the same `FileUploaded` event twice (at-least-once delivery), it must not double-transcode or double-charge compute.
- the Kafka consumer and BullMQ worker are separate reliability stages: the service must make the Kafka-to-BullMQ handoff duplicate-safe, and a worker retry must be safe even if FFmpeg or an upload step partially completed;
- BullMQ concurrency limits control how many FFmpeg jobs each worker may start, while Kubernetes later controls how many worker pods exist; these are two different concurrency/scaling layers.

**Why FFmpeg-as-a-subprocess is enough, and doesn't need a CPU-bound rewrite**

This is worth explaining explicitly, because it looks at first glance like Node.js — famously single-threaded — shouldn't be trusted with something as CPU-heavy as video encoding.

- FFmpeg is a separate, independently compiled native program written in C. When the NestJS worker calls it (via Node's `child_process.spawn`), it hands the actual encoding work to that separate OS process entirely. That process gets its own CPU time from the operating system scheduler — it does not run on Node's event loop or compete with it.
- Node's job in this picture is narrow and exactly what it's good at: receive a Kafka message, start the FFmpeg process, watch it (read progress from stdout/stderr, know when it exits and with what status), then do I/O afterward — upload files to S3, write rows to Postgres, publish the completion event. All of that is I/O-bound, which is precisely where Node's non-blocking event loop shines.
- Concretely: if 10 videos are transcoding at once, that's 10 separate FFmpeg OS processes each getting real CPU cores, while one Node process comfortably manages watching all 10 and handling their I/O without blocking on any of them. The "CPU-intensive part" was never actually running inside the Node process to begin with.
- The only place Node's single thread would become a real problem is if you tried to do the pixel-level video/image processing *in JavaScript itself* (e.g. a hand-rolled encoder or per-frame pixel manipulation library running in-process) — nothing in this project does that, and nothing should, since a mature native tool (FFmpeg) already solves it correctly.
- Where you do have to be careful: don't let the Node process's *own* CPU usage creep up doing things it shouldn't — e.g. parsing huge JSON progress output synchronously, or looping over file bytes in JS instead of streaming them. Keep Node doing orchestration/I/O, keep FFmpeg doing encoding, and the split stays clean.

This is the general pattern worth remembering: a language choice matters most for the work that actually executes *inside* that language's runtime. Work you hand off to a separate native process is governed by that process's own execution model, not the orchestrating language's.

---

# 30.2 Video Player Architecture (Extension)

This extends §30.1 and Section 34 (Frontend Architecture) and is implemented in Milestone 24.2. Nothing above is changed.

The Next.js video player will additionally cover:

- HLS playback via `hls.js` (or native HLS where the browser supports it, e.g. Safari);
- adaptive bitrate switching driven by measured bandwidth/buffer health, with a manual quality override in the UI;
- graceful fallback to a lower rendition (or a "buffering, switching quality" state) instead of stalling;
- playback position tracking and resume-from-last-position;
- autoplay-next-video within a course, driven by the course's lecture ordering, with a cancellable "up next" countdown UI;
- respecting course access control — the player must not be able to fetch renditions for a lecture the learner isn't enrolled in;
- graceful UI states for "processing" (video uploaded but not yet ready) vs "ready" vs "failed."

---

# 30.3 CDN Delivery, Signed Access, and Seeking Mechanics (Extension)

This extends §30.1 and §30.2 and is implemented as part of Milestone 24.2. Nothing above is changed. This section exists because "adaptive playback" alone doesn't explain *how the video actually streams properly* — that requires three more pieces.

**1. Why S3 alone is not enough — CDN in front of S3**

```text
Player requests manifest/segment
   |
CloudFront (CDN, edge cache)
   |
   +--> cache hit --> return from edge (fast, close to learner)
   +--> cache miss --> fetch from S3 (origin) --> cache it --> return
```

- serving segments directly from S3 to every learner works for a demo but is slow (single region) and expensive (repeated origin fetches) at real scale;
- a CDN caches segments at edge locations close to the learner and only hits S3 on a cache miss;
- this is the same reason YouTube/Netflix never serve video straight from their origin storage.

**2. Why per-request API auth doesn't scale — signed URLs/cookies instead**

- checking "is this learner enrolled?" against the database on *every single segment request* (there can be hundreds per video) would overwhelm the Enrollment/Course services;
- instead, when the player first requests to play a lecture, the backend does **one** authorization check, then issues a short-lived signed URL (or signed cookie, which covers every segment for that session) that the CDN itself validates — no further backend calls per segment;
- the signature expires after a short window, so a leaked link stops working quickly, and it's scoped to a specific video/lecture so it can't be reused elsewhere.

**3. How seeking and buffering actually work with HLS**

- the manifest (`.m3u8`) lists every segment and its duration; when a learner drags the seek bar, the player looks up which segment covers that timestamp and requests it directly — it does not need to download everything before that point;
- the player keeps a rolling buffer (typically 10–30 seconds ahead) and continuously downloads the next segment slightly before it's needed;
- if a segment download is slow, the player either drops to a lower-quality rendition's version of that segment (adaptive bitrate reacting to a slow network) or shows a buffering spinner if it has no better option — this is the runtime behavior that makes "auto fallback to quality based on bandwidth" actually happen, not just a theoretical setting.

Milestone 24.2 will implement all three of these, not just the player UI — CDN configuration and signed-URL issuance are part of the backend side of that milestone.

---

# 30.4 Payment-Gated Video Access — End-to-End Security (Extension)

This extends §30.3 and directly answers: *"only a user who paid should be able to watch."* It ties the video pipeline back to the authoritative Payment (Milestone 16), Enrollment (Milestone 7), and Saga (Milestones 17–19, especially the orchestrated purchase flow in Milestone 18) work already defined elsewhere in this document. Nothing above is changed.

**1. Where the actual payment check happens**

```text
Learner clicks "Play" on a lecture
   |
Backend: "does this learner have an active EnrollmentCreated
          for this course?" (checked against Enrollment Service,
          not trusted from the client)
   |
   +--> NOT enrolled --> reject, no signed URL issued
   |
   +--> enrolled --> issue short-lived signed URL/cookie for this lecture
                       |
                       CDN validates the signature on every segment request
                       (no further backend/database call per segment)
```

- the check is against the Enrollment Service's own state, which only exists because of a successful `PaymentSucceeded` → `EnrollmentCreated` flow from the Payment/Saga milestones — a learner can't fake enrollment from the client, since the client never controls this state;
- this is the single choke point: everything downstream (CDN, segments, player) trusts the signature, not the learner's claim of having paid.

**2. What happens when access should stop (refund/cancellation)**

- when a refund succeeds, the Enrollment Service marks enrollment as revoked (this is already covered by the Saga/compensation milestones);
- because signed URLs/cookies are short-lived (minutes, not hours), revocation doesn't require actively killing an in-progress session — it simply means the *next* request for a new signed URL is rejected; any already-issued URL naturally expires within minutes;
- this is a deliberate tradeoff: simpler than building real-time session revocation, acceptable because the exposure window is small and bounded by the token TTL.

**3. Preventing bypass of the signed URL entirely**

- the S3 bucket holding processed video must **not** be publicly readable — it should only be reachable through the CDN, enforced via an Origin Access Control/Origin Access Identity, so nobody can skip the signed-URL check by guessing or finding a direct S3 object key;
- this is a common real-world misconfiguration to call out explicitly: a "secure" signed-URL system is worthless if the origin bucket is still publicly reachable underneath it.

**4. The honest security boundary — what signed URLs do *not* solve**

- a signed URL stops someone from watching *without paying* (no valid session = no playable stream);
- it does **not** stop a paying learner from screen-recording the video, downloading segments during a valid session and reassembling them, or sharing their account login;
- solving *that* class of problem is DRM (e.g. Widevine/FairPlay/PlayReady license-based encryption) and/or forensic watermarking — genuinely complex, licensing-heavy systems that are explicitly **out of scope for the core project** (see §81 Optional Advanced Extensions) but worth naming so it's clear what "secure" means here: *access-gated*, not *copy-proof*. Every mainstream ed-tech platform without enterprise DRM has this same boundary.

---

# 31. Search Architecture

Search indexing will be asynchronous.

```text
Course Service
   |
CoursePublished / CourseUpdated
   |
Kafka
   |
Search Service
   |
OpenSearch
```

Topics:

- index mappings;
- analyzers;
- search ranking;
- filters;
- pagination;
- autocomplete concepts;
- eventual consistency;
- full reindex;
- zero-downtime index alias switching.

Normal incremental indexing remains Kafka-driven because `CoursePublished` / `CourseUpdated` are domain events. A **full reindex**, however, is operator/application-owned work rather than a new business fact. Milestone 26 will use BullMQ to coordinate bounded reindex batches, retries, progress, and worker concurrency while OpenSearch aliases provide the zero-downtime cutover.

---

# 32. RAG Architecture

```text
Course File
   |
FileUploaded event
   |
RAG ingestion worker
   |
extract text
   |
chunk
   |
embed
   |
Vector DB

Question
   |
RAG API
   |
authorization filter
   |
retrieve
   |
rerank
   |
LLM
   |
grounded answer + sources
```

---

# 33. RAG Production Concerns

We will not stop at a basic vector search demo.

Topics include:

- chunking strategy;
- overlap;
- metadata;
- embedding model version;
- vector dimension changes;
- re-indexing;
- hybrid search;
- reranking;
- course access control;
- tenant isolation;
- prompt injection from documents;
- malicious document content;
- hallucination;
- citations;
- evaluation datasets;
- recall/precision concepts;
- answer quality evaluation;
- latency budgets;
- token usage;
- semantic caching;
- failure fallback.

---

# 34. Frontend Architecture

The Next.js application will cover:

- App Router architecture;
- server vs client component decisions;
- authentication integration;
- API client layer;
- typed contracts;
- route protection;
- query caching;
- optimistic UI where appropriate;
- WebSocket integration;
- error boundaries;
- loading states;
- pagination;
- upload flows;
- observability hooks.

We will avoid putting backend business rules in the frontend.

---

# 35. Monorepo vs Polyrepo

We will study both.

For this learning project we will initially use a monorepo because it reduces setup overhead while retaining independently deployable services.

Possible structure:

```text
learning-platform/
│
├── apps/
│   ├── web/
│   ├── api-gateway/
│   ├── auth-service/
│   ├── user-service/
│   ├── course-service/
│   ├── enrollment-service/
│   ├── progress-service/
│   ├── payment-service/
│   ├── notification-service/
│   ├── file-service/
│   ├── search-service/
│   ├── chat-service/
│   └── rag-service/
│
├── packages/
│   ├── contracts/
│   ├── observability/
│   ├── config/
│   ├── testing/
│   └── eslint-config/
│
├── infra/
│   ├── terraform/
│   ├── kubernetes/
│   ├── helm/
│   └── argocd/
│
├── docs/
│   ├── adr/
│   ├── architecture/
│   ├── runbooks/
│   └── api/
│
└── .github/
    └── workflows/
```

Shared packages will contain technical primitives and contracts, **not shared business-domain models that tightly couple services**.

---

# 36. Local Development Environment

We will create a reproducible environment using Docker Compose.

Expected local dependencies:

```text
PostgreSQL
Kafka
Kafka UI
Redis
MinIO or S3-compatible local storage
OpenSearch
OpenSearch Dashboards
Prometheus
Grafana
OpenTelemetry Collector
```

Not every dependency will be introduced on day one.

We will add infrastructure only when a milestone needs it.

BullMQ does not add another broker container in local development; it uses Redis. For learning convenience, the local project may use the same Redis server with separate BullMQ prefixes. Before production deployment we will split cache/presence and BullMQ job-state roles where their persistence/eviction requirements differ.

---

# 37. Database Migrations

Every service owns its migrations.

We will cover:

- migration creation;
- migration execution;
- rollback limitations;
- backward compatibility;
- expand/migrate/contract;
- avoiding destructive deploy-time changes;
- deployment ordering.

Example safe evolution:

```text
Release 1:
add nullable column

Release 2:
start writing new column

Migration:
backfill historical rows

Release 3:
stop reading old column

Release 4:
remove old column
```

---

# 38. Observability

We will treat observability as three correlated signals.

## Logs

Structured JSON logs containing fields such as:

```json
{
  "level": "info",
  "service": "course-service",
  "traceId": "...",
  "requestId": "...",
  "message": "Course published"
}
```

## Metrics

Examples:

```text
http_request_duration_seconds
http_requests_total
kafka_consumer_lag
bullmq_queue_depth
bullmq_oldest_waiting_job_seconds
bullmq_job_failures_total
bullmq_job_duration_seconds
db_query_duration
cache_hit_total
payment_failure_total
active_websocket_connections
rag_retrieval_latency
```

## Traces

A single user request should be traceable across multiple services.

```text
Browser
  -> API Gateway
      -> Course Service
          -> PostgreSQL
          -> Kafka
```

---

# 39. OpenTelemetry

We will use OpenTelemetry instrumentation so that traces, metrics, and log context are not hard-wired to one observability vendor.

Topics:

- spans;
- traces;
- propagation;
- baggage concepts;
- context;
- trace IDs;
- instrumentation;
- collector;
- exporters.

---

# 40. Prometheus

Prometheus will collect service and Kubernetes metrics.

We will cover:

- counters;
- gauges;
- histograms;
- labels;
- cardinality;
- scraping;
- ServiceMonitor concepts;
- alert rules.

---

# 41. Grafana

Grafana dashboards will include:

- API latency;
- throughput;
- error rate;
- CPU;
- memory;
- pod health;
- database pool saturation;
- Kafka lag;
- BullMQ queue depth, oldest waiting job, job latency, retry/failure rate, and worker saturation;
- Redis performance;
- WebSocket connections;
- payment failures;
- RAG latency.

---

# 42. SLI, SLO, and Alerting

We will distinguish:

- metric;
- alert;
- SLI;
- SLO;
- SLA.

Example service SLI:

```text
successful HTTP requests / total HTTP requests
```

Example latency SLO:

```text
99% of course-read requests complete under an agreed threshold
```

We will prefer symptom-based alerts over noisy infrastructure alerts where possible.

---

# 43. Testing Strategy

Microservices require more than unit tests.

We will build a test pyramid covering:

## Unit tests

Business logic without external dependencies.

## Integration tests

Real database/broker/cache where valuable.

## API tests

Service HTTP behavior.

## Contract tests

Producer/consumer API and event compatibility.

## End-to-end tests

Important user journeys.

## Performance tests

Latency and throughput.

## Resilience tests

Dependency failure and recovery.

---

# 44. Testcontainers

Where practical, integration tests will use disposable infrastructure such as:

- PostgreSQL;
- Kafka;
- Redis (including BullMQ queue/worker integration where relevant).

BullMQ integration tests must verify more than `queue.add()`: worker execution, retry/backoff behavior, duplicate-safe job identity/idempotency, failure state, and recovery after worker restart where the milestone requires it.

This prevents integration tests from depending on a developer's manually configured machine.

---

# 45. Consumer-Driven Contract Testing

We will study contract testing for service APIs.

Goal:

Prevent one service from deploying an API change that silently breaks another service.

We will also apply equivalent thinking to event schemas.

---

# 46. Performance and Load Testing

We will use tools such as k6 for realistic load testing.

Scenarios:

- course browsing;
- login;
- enrollment;
- payment webhook bursts;
- WebSocket connections;
- search;
- RAG queries.

Topics:

- latency percentiles;
- throughput;
- saturation;
- bottlenecks;
- connection pools;
- autoscaling thresholds.

---

# 47. Failure and Chaos Scenarios

We will deliberately test scenarios such as:

- Course Service unavailable;
- Payment Service timeout;
- Kafka unavailable;
- duplicate Kafka event;
- BullMQ Redis/backend unavailable while producing a job;
- BullMQ worker terminates after starting work but before completion acknowledgement;
- BullMQ backlog/oldest-job age grows while workers are saturated;
- Redis unavailable;
- database restart;
- pod termination during request;
- pod termination during Kafka processing;
- RAG provider timeout;
- S3 failure;
- downstream latency spike.

The purpose is to understand system behavior, not simply prove the happy path.

---

# 48. Docker

Every deployable application will receive a production-oriented Dockerfile.

Topics:

- multi-stage builds;
- small runtime image;
- build cache;
- deterministic installs;
- non-root process;
- health checks;
- environment configuration;
- graceful shutdown;
- container signals;
- image tagging.

---

# 49. Kubernetes Fundamentals

We will learn and use:

- Pod;
- Deployment;
- ReplicaSet;
- Service;
- Ingress / Gateway concepts;
- ConfigMap;
- Secret;
- Namespace;
- Job;
- CronJob;
- PersistentVolume concepts;
- ServiceAccount.

---

# 50. Production Kubernetes Topics

We will add:

- resource requests;
- resource limits;
- readiness probes;
- liveness probes;
- startup probes;
- Horizontal Pod Autoscaler;
- Pod Disruption Budgets;
- topology spread;
- rolling updates;
- graceful termination;
- priority concepts;
- NetworkPolicy;
- Pod Security concepts;
- autoscaling;
- event/queue-driven autoscaling concepts (for example KEDA), including BullMQ queue depth/oldest-job-age signals where a supported scaler or exported metric is appropriate;
- independent BullMQ worker Deployments with explicit concurrency, CPU/memory requests/limits, and graceful termination;
- dedicated compute worker pools where justified;
- taints/tolerations and workload placement;
- PriorityClass for protecting latency-sensitive services;
- cluster upgrades.

---

# 51. Helm

We will package Kubernetes application configuration using Helm.

Topics:

- chart;
- values;
- templates;
- environment values;
- chart versioning;
- reusable deployment defaults.

---

# 52. AWS Target Architecture

AWS services will likely include:

```text
Route 53
   |
CloudFront
   |
AWS WAF
   |
Application Load Balancer
   |
EKS
   |
   +--> NestJS services
   +--> Next.js workload where appropriate
   |
   +--> RDS / Aurora PostgreSQL
   +--> Amazon MSK
   +--> ElastiCache / Redis for cache and presence
   +--> dedicated Redis/ElastiCache role for BullMQ job state where production requirements justify separation
   +--> Amazon S3
   +--> Amazon OpenSearch Service
   +--> Secrets Manager
   +--> KMS
   +--> ECR
```

We will compare managed services with running everything inside Kubernetes.

---

# 53. AWS Networking

We will understand:

- VPC;
- availability zones;
- public subnets;
- private subnets;
- route tables;
- Internet Gateway;
- NAT Gateway;
- security groups;
- load balancers;
- private service connectivity concepts;
- DNS.

Workloads and databases will not be exposed publicly without a reason.

---

# 54. AWS Identity

We will avoid long-lived AWS access keys in workloads where possible.

Topics:

- IAM users;
- IAM roles;
- policies;
- least privilege;
- workload identity;
- EKS Pod Identity / service account concepts;
- GitHub Actions OIDC authentication.

---

# 55. Secrets and Encryption

We will cover:

- AWS Secrets Manager;
- KMS;
- encryption at rest;
- TLS in transit;
- secret rotation;
- Kubernetes secret delivery;
- access auditing.

---

# 56. Infrastructure as Code with Terraform

AWS infrastructure will be represented as code.

Possible structure:

```text
infra/terraform/
├── modules/
│   ├── network/
│   ├── eks/
│   ├── database/
│   ├── kafka/
│   ├── redis/
│   ├── storage/
│   └── observability/
│
└── environments/
    ├── dev/
    ├── staging/
    └── prod/
```

Topics:

- providers;
- resources;
- modules;
- variables;
- outputs;
- state;
- remote state;
- locking;
- environments;
- plan;
- apply;
- drift;
- imports;
- sensitive values.

---

# 57. Environment Strategy

We will work toward:

```text
local
development
staging
production
```

We will discuss:

- configuration differences;
- data differences;
- deployment promotion;
- environment parity;
- ephemeral preview environments as an advanced option.

---

# 58. CI with GitHub Actions

Pull request pipeline:

```text
checkout
   |
install
   |
lint
   |
typecheck
   |
unit tests
   |
integration tests
   |
contract tests
   |
build
   |
container build
   |
security scan
```

Only validated code should become a deployable artifact.

---

# 59. CD

Production delivery will evolve toward:

```text
Git commit
   |
GitHub Actions
   |
Docker image
   |
Amazon ECR
   |
update deployment configuration
   |
Argo CD
   |
EKS
```

We will compare:

- push-based deployment;
- pull-based GitOps.

---

# 60. GitOps with Argo CD

Argo CD will be introduced after Kubernetes fundamentals are understood.

Topics:

- desired state;
- Git as deployment source of truth;
- sync;
- drift;
- rollback;
- environment promotion;
- auditability.

---

# 61. Deployment Strategies

We will learn:

- rolling deployment;
- recreate;
- blue/green concepts;
- canary concepts;
- feature flags;
- rollback.

We will discuss how database migrations make rollback more complicated than simply deploying an older container image.

---

# 62. GitHub Actions Security

Topics:

- least-privilege workflow permissions;
- protected environments;
- approvals;
- OIDC to AWS;
- avoiding long-lived cloud keys;
- third-party action security;
- secret handling;
- concurrency protection.

---

# 63. Health Checks

Each service will eventually expose:

```text
/live
/ready
/metrics
```

Conceptual difference:

## Liveness

Is the process alive?

## Readiness

Can it currently receive traffic?

A process can be alive but not ready.

---

# 64. Graceful Shutdown

During Kubernetes termination:

1. stop accepting new requests;
2. finish in-flight work;
3. stop consuming new Kafka messages;
4. finish/commit safe Kafka message processing;
5. stop claiming new BullMQ jobs;
6. finish safely completable in-flight jobs or allow them to become retryable according to the queue policy;
7. close queue/Redis and database connections;
8. exit.

This is particularly important for:

- WebSockets;
- Kafka consumers;
- BullMQ workers, especially long-running jobs;
- payment processing.

---

# 65. Operational Runbooks

We will create runbooks for common failures.

Examples:

- Kafka consumer lag increasing;
- BullMQ queue depth/oldest-job age increasing;
- BullMQ workers repeatedly failing/stalling or Redis queue storage approaching capacity;
- database connections exhausted;
- 5xx rate spike;
- Redis unavailable;
- chat connection failures;
- payment webhook backlog;
- RAG latency spike.

A production architecture is incomplete if nobody knows how to operate it.

---

# 66. Architecture Decision Records

Important architecture decisions will be documented as ADRs.

Example:

```text
ADR-001: Kafka as primary event backbone
ADR-002: Database-per-service ownership
ADR-003: REST for external APIs
ADR-004: Transactional outbox for domain events
ADR-005: Argo CD for Kubernetes CD
```

Each ADR records:

- context;
- decision;
- alternatives;
- consequences.

---

# 67. Architecture Documentation

We will maintain:

- system context diagram;
- container/service diagram;
- important sequence diagrams;
- event flows;
- database ownership map;
- dependency map;
- threat model;
- ADRs;
- API documentation;
- event catalog;
- runbooks.

---

# 68. Backups and Disaster Recovery

Topics:

- automated database backups;
- point-in-time recovery;
- S3 durability assumptions and versioning where appropriate;
- backup retention;
- restore testing;
- infrastructure recreation;
- RPO;
- RTO;
- regional failure concepts.

A backup is not trusted until restoration has been tested.

---

# 69. Data Retention and Privacy

We will discuss engineering support for:

- account deletion;
- data retention;
- audit retention;
- PII minimization;
- data export concepts;
- deletion propagation across services;
- anonymization;
- log redaction.

This is an engineering treatment of privacy requirements, not jurisdiction-specific legal advice.

---

# 70. Cost Engineering

Production architecture also has financial constraints.

We will inspect costs associated with:

- Kubernetes worker capacity;
- NAT gateways;
- Kafka/MSK;
- RDS;
- OpenSearch;
- logs;
- metrics cardinality;
- data transfer;
- S3;
- AI token usage.

We will discuss when a simpler architecture is cheaper and operationally better.

---

# 71. Capacity Planning

We will define example workload assumptions:

```text
registered users
daily active users
requests/second
concurrent WebSockets
messages/second
course file size
search QPS
Kafka events/second
BullMQ jobs/second, queue depth, oldest-job age, and worker concurrency
RAG requests/minute
```

Then reason about:

- scaling;
- partition count;
- DB pools;
- replicas;
- storage;
- cache capacity.

---

# 72. Multi-Tenancy Concepts

Even if the first product behaves as a single tenant, we will discuss:

- tenant IDs;
- authorization boundaries;
- data isolation;
- tenant-aware cache keys;
- tenant-aware events;
- tenant-aware RAG retrieval.

This is useful for understanding SaaS architecture.

---

# 73. Feature Flags

We will cover feature flags for:

- staged rollout;
- disabling risky functionality;
- gradual enablement;
- experiments.

We will also discuss why feature flags require lifecycle management and cleanup.

---

# 74. API and Event Compatibility

Independent deployments require compatibility.

We will practice:

- adding fields safely;
- avoiding destructive contract changes;
- deprecation;
- versioning;
- consumer compatibility;
- migration windows.

---

# 75. Production Readiness Review

Before calling the project production ready, we will review:

## Architecture

- clear service boundaries;
- no cross-service DB access;
- documented APIs/events.

## Reliability

- timeouts;
- retry policy;
- idempotency;
- outbox;
- DLQ;
- BullMQ job idempotency/deduplication, retry budgets, failed-job handling, and backlog recovery;
- BullMQ datastore persistence/non-eviction configuration where used;
- graceful shutdown.

## Security

- authentication;
- authorization;
- secret management;
- least privilege;
- rate limiting;
- network restrictions.

## Operations

- logs;
- metrics;
- traces;
- dashboards;
- alerts;
- runbooks.

## Delivery

- CI;
- immutable images;
- infrastructure as code;
- automated deployments;
- rollback strategy.

## Data

- migrations;
- backup;
- restore procedure;
- retention.

## Testing

- unit;
- integration;
- contract;
- e2e;
- performance;
- resilience.

---

# 76. Important End-to-End Workflows We Will Build

## Workflow A — Registration

```text
User
 -> Auth Service
 -> UserCreated event
 -> User Service
 -> Notification Service
```

---

## Workflow B — Course Publishing

```text
Instructor
 -> Course Service
 -> CoursePublished
      -> Search Service
      -> Notification Service
      -> Audit pipeline
```

---

## Workflow C — Course Purchase

```text
Student
 -> Purchase/Enrollment workflow
 -> Payment Service
 -> Payment Provider
 -> PaymentSucceeded
 -> Enrollment Service
 -> EnrollmentCreated
 -> Notification Service
```

Failure path:

```text
Payment succeeds
Enrollment fails
 -> compensation
 -> refund/cancel payment
```

---

## Workflow C.1 — Refund / Chargeback and Access Revocation (Extension)

```text
Learner or Support Agent
 -> refund request / dispute event
 -> Payment Service ledger + refund/dispute state machine
 -> Payment Provider
 -> RefundCompleted (or chargeback review state)
      -> Enrollment Service revokes/updates entitlement when policy requires
      -> Notification Service informs learner
      -> Audit / Activity Pipeline records privileged/security-sensitive transitions
```

The support-ticket workflow, partial refunds, policy-based auto-refunds, and chargebacks remain distinct states rather than being collapsed into one mutable payment status.

---

## Workflow D — File Upload

```text
Browser
 -> File Service
 -> pre-signed URL
 -> S3
 -> FileUploaded
 -> processing
 -> RAG ingestion
```

---

## Workflow D.1 — Video Upload and Adaptive Playback (Extension)

```text
Instructor uploads lecture video
 -> Browser -> pre-signed URL -> S3 (raw)
 -> FileUploaded event
 -> Video Processing Worker
      -> transcode renditions + HLS packaging
      -> thumbnail
 -> VideoProcessingCompleted event
 -> Notification Service (video ready)
 -> Course Service (lecture marked playable)

Student plays lecture
 -> Frontend player requests manifest (access-controlled)
 -> hls.js adapts quality to bandwidth
 -> on completion -> autoplay next lecture in course
```

---

## Workflow E — Search

```text
Course Updated
 -> Kafka
 -> Search Service
 -> OpenSearch

Student
 -> Search API
 -> OpenSearch
```

---

## Workflow F — Chat

```text
Student A
 -> WebSocket Gateway A
 -> persist
 -> Redis/Kafka fan-out
 -> WebSocket Gateway B
 -> Student B
```

---

## Workflow G — AI Course Assistant

```text
Student asks question
 -> RAG Service
 -> verify course access
 -> retrieve relevant chunks
 -> rerank
 -> LLM
 -> answer with course citations
```

---

## Workflow H — Coding Submission, Grading, and Similarity Analysis

```text
Learner submits code
 -> Assessment Service stores submission
 -> SubmissionCreated
 -> Kafka
      -> Code Execution / Grading Worker
           -> isolated execution + limits + tests
           -> GradingCompleted
      -> Content Similarity Worker
           -> tokenize/fingerprint/compare
           -> SimilarityAnalysisCompleted
 -> Assessment Service consumes results
 -> learner sees grading result
```

The compute workers are asynchronous and resource-bounded. The Go versions are required benchmark implementations; the final retained runtime is decided from measurements in Milestone 38.5.

---

# 77. Concepts We Will Be Able to Explain by the End

You should be able to explain, not just copy code for:

- *(additions from §79.1)* ubiquitous language, context mapping and anti-corruption layers, aggregates as consistency boundaries, Conway's law, fallacies of distributed computing, CAP/PACELC and consistency models, time/ordering without a global clock, why not 2PC, cross-service queries (API composition vs read models), CQRS/event sourcing trade-offs, domain vs integration events, partition keys and hot partitions, log compaction, consumer lag, distributed locks and fencing tokens, deadline propagation, jitter and thundering herd, chatty services, service discovery models, API evolution, zero-trust, Twelve-Factor, golden-path service templates, strangler fig migration, microservice anti-patterns;
- why microservices exist;
- when not to use microservices;
- service boundaries;
- bounded contexts;
- database per service;
- eventual consistency;
- strong consistency;
- REST vs gRPC;
- commands vs events;
- event stream vs work queue vs scheduled job;
- why Kafka and BullMQ coexist instead of replacing one another;
- Kafka partitions;
- consumer groups;
- offset handling;
- idempotency;
- at-least-once delivery;
- outbox;
- inbox;
- saga;
- choreography;
- orchestration;
- compensation;
- retries;
- BullMQ queue/job/worker lifecycle, delayed jobs, backoff, job schedulers, concurrency, deduplication, and failure recovery;
- circuit breakers;
- cache invalidation;
- WebSocket scaling;
- distributed tracing;
- SLI/SLO;
- Kubernetes probes;
- HPA;
- PDB;
- rollout strategies;
- GitOps;
- IaC;
- disaster recovery;
- immutable payment ledgers, refund state machines, chargebacks, and access revocation;
- audit records vs application logs;
- RAG ingestion and retrieval;
- background video transcoding and multi-rendition encoding;
- adaptive bitrate streaming (HLS) and why a single MP4 can't do it;
- bandwidth-based adaptive playback on the frontend;
- assessment/submission event flows;
- resource-bounded execution of untrusted code behind an isolation boundary;
- content fingerprinting/similarity analysis;
- benchmark-driven polyglot architecture decisions rather than language-by-assumption.

---

# 78. Engineering Deliverables

By the end, the repository should contain more than application code.

```text
source code
unit tests
integration tests
contract tests
end-to-end tests
load tests
Dockerfiles
Docker Compose
Kubernetes manifests / Helm charts
Terraform
GitHub Actions
Argo CD configuration
OpenAPI docs
event schemas
architecture diagrams
ADRs
dashboards
alert rules
runbooks
threat model
backup/restore guide
production readiness checklist
```

---

# 79. What We Will Deliberately Avoid

We will avoid adding technology without a concrete problem.

Examples:

- service mesh before service-to-service security/networking is understood;
- CQRS everywhere;
- event sourcing everywhere;
- multiple databases only to look “microservice-like”;
- Kubernetes before applications work locally;
- Kafka for simple synchronous queries;
- Redis as a permanent source of truth;
- shared database tables between services;
- one massive shared “common” package containing all business models.

Advanced patterns will be introduced only when their tradeoffs are visible.

---

# 79.1 Additional Core Microservice Topics (Gap-Fill Additions)

These topics were not explicitly covered elsewhere in this curriculum (or were only mentioned as things to avoid). They are **mandatory teaching topics** in the core path because a strong microservices engineer must be able to explain them. Each topic lists the milestone where it is taught. "Concept" means it must be taught and checked; "Implement" means it is also built in the project.

Nothing in §79 (What We Will Deliberately Avoid) changes: avoiding a pattern *everywhere* is different from not learning it. The learner must understand these patterns well enough to explain **when to use them and when not to**.

## 79.1.1 Domain-Driven Design — strategic design

- **Ubiquitous language** — one shared vocabulary per bounded context; the same word (e.g. "course", "student") can mean different things in different contexts. *(Concept — Milestone 0, Section 0.7)*
- **Context mapping** — how bounded contexts relate: customer/supplier, conformist, **anti-corruption layer (ACL)**, **shared kernel**, open host service, published language, separate ways. *(Concept — Milestone 0, Section 0.7; Implement an ACL at the Payment Service's external provider boundary in Milestone 16)*
- **Aggregates and invariants** — an aggregate is the consistency boundary inside one service; one transaction changes one aggregate; cross-aggregate rules become eventual. *(Concept — Milestone 0, Section 0.9; Implement — Milestone 6 Course aggregate)*

## 79.1.2 Organisation and ownership

- **Conway's law** and team topology — system boundaries tend to mirror team communication boundaries; why service boundaries are also ownership boundaries. *(Concept — Milestone 0, Section 0.7; revisit in Milestone 71)*

## 79.1.3 Distributed systems foundations

- **Fallacies of distributed computing** (the network is reliable, latency is zero, bandwidth is infinite, the network is secure, topology doesn't change, there is one administrator, transport cost is zero, the network is homogeneous). *(Concept — Milestone 0, Section 0.6)*
- **CAP theorem and PACELC** — what they really say (a trade-off under network partition, and latency vs consistency otherwise), and common misreadings. *(Concept — Milestone 0, Section 0.9; revisit Milestones 10 and 30)*
- **Consistency models** — strong consistency, eventual consistency, read-your-own-writes, monotonic reads; how to design UX for eventual consistency (e.g. "enrollment pending"). *(Concept — Milestone 0, Section 0.9; Implement read-your-writes handling in Milestone 18)*
- **Time and ordering** — there is no reliable global clock; clock skew; why to use version numbers/sequence numbers instead of timestamps to order updates; handling out-of-order and duplicate events. *(Concept — Milestone 10; Implement version checks in Milestone 14)*
- **Why not two-phase commit (2PC/XA)** across services — blocking, coordinator failure, poor support in brokers/cloud databases — and why sagas exist instead. *(Concept — Milestone 17)*

## 79.1.4 Data across services

- **Cross-service queries** — API composition (BFF calls several services and joins results) vs locally-owned **read models / materialized views** built from events; trade-offs of each; who owns duplicated data. *(Concept — Milestone 0, Section 0.9; Implement API composition in Milestone 9 and an event-built read model in Milestone 25)*
- **CQRS and event sourcing — concept level** — what each is, the problems they solve, their real costs, and why this project does not use them everywhere. *(Concept — consolidation after Milestone 19; implementation stays optional per §81)*
- **Splitting data when extracting a service** — copying data, dual-writes danger, backfill, cut-over, verification. *(Concept — Milestone 0, Section 0.5; revisit in Milestone 65)*

## 79.1.5 Events and Kafka depth

- **Domain events vs integration events** — internal facts inside a service vs public, versioned contracts published to other services; why not to leak internal models. *(Concept — Milestone 0, Section 0.12; Implement — Milestone 11)*
- **Partition key design and hot partitions** — per-key ordering, skewed keys, re-partitioning cost. *(Concept + Implement — Milestone 10)*
- **Log compaction** — compacted topics for "latest state per key" vs time-retained event logs. *(Concept — Milestone 10)*
- **Consumer lag** as a health and scaling signal. *(Concept — Milestone 10; Implement metric/alert — Milestone 40)*

## 79.1.6 Coordination

- **Distributed locks, leader election, and fencing tokens** — why a lock without a fencing token is unsafe when processes pause; risks of Redis-based locks; prefer designs that do not need locks (idempotency, unique constraints, single-partition ownership). *(Concept — Milestone 22 for single-runner scheduled jobs; revisit Milestone 30)*

## 79.1.7 Communication and resilience depth

- **Deadline / timeout propagation** across a call chain (a downstream timeout must be shorter than the caller's remaining time). *(Concept + Implement — Milestone 34)*
- **Retry with exponential backoff and jitter**, **thundering herd**, **load shedding**, **backpressure**, **bulkheads**, **circuit breakers** — each with the failure it prevents. *(Concept + Implement — Milestone 34; already referenced in §21)*
- **Chatty services and cross-service N+1 calls** — detecting them and fixing with batch endpoints, composition, or local read models. *(Concept — Milestone 9)*
- **Service discovery models** — client-side vs server-side discovery, DNS caching pitfalls. *(Concept — Milestone 2 locally, Milestone 50 in Kubernetes; extends §22)*
- **API evolution** — versioning strategies, deprecation policy, tolerant reader, additive-only changes. *(Concept — Milestone 3 for HTTP, Milestone 11 for events; extends §74)*

## 79.1.8 Security model

- **Zero-trust between services** — do not trust traffic because it is "internal"; service identity, mTLS as a concept, token propagation vs service credentials. *(Concept — Milestone 0, Section 0.17 preview; Implement — Milestones 35 and 57; mTLS/service mesh implementation stays optional per §81)*

## 79.1.9 Engineering platform

- **Twelve-Factor App** principles and how each maps to this project. *(Concept — Milestone 1)*
- **Service template / golden path** — a standard starter for new services (config, logging, health, tracing, tests) so every service is production-ready by default. *(Concept + Implement — Milestone 1; revisit Milestone 71)*

## 79.1.10 Migration and anti-patterns

- **Strangler fig pattern** and **branch by abstraction** — how real companies move from a monolith to microservices step by step. *(Concept — Milestone 0, Section 0.5; consolidation exercise after Milestone 9)*
- **Microservice anti-patterns** — distributed monolith, entity services (one service per table), shared database, long synchronous call chains, nano-services, shared "common" domain library. *(Concept — Milestone 0, Section 0.6; revisit in Milestone 76)*

These topics are also added to §77 (Concepts We Will Be Able to Explain by the End).

---

# 79.2 Core Path, Pacing, and Cloud Cost Guardrails (Addition)

## Core microservices checkpoint (not a scope cut)

The full curriculum is long. To protect motivation and give an early complete result, the mentor should treat **Milestones 0–20** (plus the §79.1 concepts assigned to them) as the **Core Microservices Checkpoint**: at that point the learner should be able to design, build, and defend an event-driven, multi-service system with sagas, outbox/inbox, idempotency, retries/DLQ, and reconciliation, running locally.

This checkpoint **does not remove** any later milestone. After it, the learner chooses to continue in order, and may revisit pacing.

## Pacing

- A session should normally cover **one to three concept replies**, not a whole milestone.
- After every 3–4 milestones, run a **Periodic Consolidation** session (see that section) that includes at least one §79.1 transfer question.
- If the learner is inactive for a long time, start the next session with a 5-minute recall check of the last recorded concepts before teaching anything new.

## 2027 weekly pacing plan (addition, 2026-12-30)

See `docs/WEEKLY_ROADMAP_2027.md` for the learner-requested 1 January–31 October 2027 weekly targets. It includes the full mandatory sequence and intermediate extensions, practical verification, assignments and consolidation; explicitly optional §81 extensions remain optional. Dates are planning targets, not progress evidence or permission to skip. At each new session read the roadmap and report planned week versus actual checkpoint; follow the exact next recorded concept. Review pace weekly, preserve depth-first teaching, and revise future targets with the learner when needed. No scope reduction or premature coding. Concept 7 — Availability remains NOT STARTED at the 2026-12-30 checkpoint and is the first lesson on 1 January.

## Cloud cost guardrails

- Everything runs **locally (Docker Compose)** until the AWS milestones (53+). No cloud resources are created earlier.
- Before creating any paid AWS resource, the mentor must: state which resources will be created, remind the learner to check current AWS pricing, and confirm a **budget alarm** (AWS Budgets) exists.
- Managed services that bill while idle (EKS control plane, NAT gateways, MSK, RDS, OpenSearch, ElastiCache, load balancers) must be destroyed with Terraform at the end of a session unless the learner explicitly chooses to keep them.
- Prefer the smallest instance sizes and single-AZ for learning, while explicitly teaching what production would do differently.

---

# Expanded Production-Grade Topics

The following topics are mandatory additions to the original roadmap. They are part of the core project, not optional extras.

## Centralized Log Storage

We will aggregate structured logs using a backend such as Grafana Loki or OpenSearch.

We will learn:

- structured JSON logging;
- correlation IDs and trace IDs;
- log shipping;
- cross-service search;
- sensitive-data redaction;
- retention;
- cardinality and cost.

Common mistakes:

- logging passwords, tokens, or secrets;
- logging entire request bodies indiscriminately;
- treating logs as an audit database;
- creating high-cardinality labels.

## Distributed Trace Storage

OpenTelemetry produces telemetry, but traces need a backend such as Grafana Tempo or Jaeger.

We will learn:

- spans and traces;
- trace storage;
- sampling;
- service dependency views;
- latency investigation;
- trace-to-log and trace-to-metric correlation.

## Admin and Back-Office Capabilities

A real platform needs privileged operational workflows.

We will cover:

- suspend/reactivate users;
- inspect and moderate courses;
- inspect enrollments;
- review payments;
- request refunds;
- retry failed workflows;
- inspect notifications;
- inspect audit history;
- manage customer support tickets (see §6.7.1 for the full refund/support workflow this connects to);
- review chargebacks/disputes flagged from payment provider webhooks.

We will focus on privileged authorization, auditability, least privilege, and separation between public and administrative APIs.

## Content Moderation and Abuse Protection

Because the platform contains chat, uploads, and user-generated content, we will cover:

- reporting messages/content;
- blocking users;
- spam controls;
- moderation states;
- administrative review;
- moderation audit trails;
- temporary suspension;
- per-user and per-IP controls.

## Payment Reconciliation

Webhook delivery alone is not enough for a production payment system.

We will periodically compare:

```text
Our Payment DB
      |
compare
      |
Payment Provider
```

We will detect and safely repair mismatches such as:

- provider says paid while local state is pending;
- provider refund succeeded but local update failed;
- webhook was permanently missed.

## Background and Scheduled Jobs

Not every asynchronous task belongs in Kafka. BullMQ is the project's concrete Node.js work-queue implementation for cases where job semantics are the better abstraction.

We will explicitly compare:

```text
domain event            -> Kafka
owned background job    -> BullMQ when durable job semantics are required
scheduled application job -> BullMQ Job Scheduler when queue semantics are useful
infrastructure/batch schedule -> Kubernetes CronJob later, when that boundary is a better fit
```

The mentor must teach BullMQ from zero before expecting the learner to use it: queue, job, producer, worker, job state transitions, Redis-backed storage in this project, serialization, concurrency, retries/backoff, delayed jobs, priorities where justified, deduplication/job identity, idempotent handlers, failed jobs, retention/auto-removal, events/metrics, Job Schedulers, graceful shutdown, and horizontal worker scaling.

Core project uses:

- payment reconciliation — schedule recurring application work and fan out bounded reconciliation jobs;
- notification delivery — Kafka event intake plus BullMQ provider-delivery jobs and retry/backoff;
- temporary upload cleanup — delayed/recurring cleanup jobs;
- expired-token cleanup where a queued/scheduled worker is preferable to an inline sweep;
- reminder notifications — delayed jobs or scheduled production according to the reminder model;
- full search reindexing — batch work with progress/retry/concurrency;
- retention jobs;
- stale saga recovery scans;
- video transcoding — Kafka `FileUploaded` event -> duplicate-safe BullMQ transcode job -> bounded FFmpeg worker pool.

Cases that remain Kafka-first:

- domain events and their history;
- events with several independently deployed consumers;
- search/audit/analytics event streams;
- cross-language grading and similarity-service contracts;
- anything that needs replay as an event stream rather than re-execution as a job.

Production rules:

- job handlers must be idempotent because retries/recovery can cause work to be attempted again;
- do not rely on a custom BullMQ job ID as the only business-level idempotency mechanism, especially after completed/failed jobs are removed;
- put only the data needed to execute the job in the queue; keep authoritative business state in the owning database;
- protect secrets/PII because job payloads are stored in the queue backend;
- configure BullMQ Redis persistence and `maxmemory-policy=noeviction`; do not treat queue keys like disposable cache keys;
- cap concurrency and job attempts; use exponential backoff/jitter where appropriate and define a retry budget across Kafka + BullMQ + downstream SDK layers;
- retain enough failed-job metadata for diagnosis without allowing completed/failed job history to grow without bound;
- monitor queue depth, oldest-job age, processing latency, failures/retries, worker saturation, and Redis memory/persistence health;
- at implementation time verify the installed BullMQ major-version documentation. Current BullMQ uses Job Schedulers for recurring work; legacy `QueueScheduler`/repeatable-job tutorials must not drive new code.

## Concrete Schema Registry Implementation

Schema governance will be implemented, not only discussed.

We will cover:

- schema registration;
- producer validation;
- consumer validation;
- compatibility modes;
- schema evolution;
- CI compatibility checks;
- version rollout.

## Feature Flags

We will implement at least one real feature flag.

Examples:

```text
rag-assistant-v2
new-search-ranking
new-payment-flow
```

We will cover rollout, targeting, kill switches, testing, and flag cleanup.

## API Abuse and Cost Protection

We will design limits based on endpoint cost.

Examples:

```text
login            -> strict IP/account limit
search           -> request limit
chat             -> messages/second
file upload      -> size + frequency limits
RAG              -> user quota + token budget
payment create   -> strict idempotent limit
```

## Incident Response and Postmortems

We will simulate a production incident end to end:

```text
Alert
  ->
Dashboard
  ->
Trace
  ->
Logs
  ->
Mitigation
  ->
Recovery
  ->
Root-cause analysis
  ->
Postmortem
  ->
Engineering actions
```

We will learn the difference between mitigation and permanent fixes.

## Service Catalog and Ownership

Every service should eventually document:

```text
name
owner
purpose
API
events published
events consumed
BullMQ queues/jobs produced or consumed where applicable
database
dependencies
SLO
dashboard
alerts
runbook
deployment
```

We will discuss service-catalog tools conceptually, but documentation is enough for the core project.

## Frontend Production Engineering

The Next.js frontend will also be production-oriented.

We will cover:

- server vs client rendering decisions;
- caching and revalidation;
- CDN behavior;
- authentication security;
- route protection;
- error boundaries;
- WebSocket reconnection UX;
- optimistic UI rollback;
- accessibility;
- frontend telemetry;
- browser error monitoring;
- Core Web Vitals concepts;
- bundle performance;
- image optimization;
- degraded-state UX.

## Production Operations Lifecycle

We will practice the full lifecycle:

```text
Design
  ->
Build
  ->
Test
  ->
Deploy
  ->
Observe
  ->
Detect
  ->
Investigate
  ->
Mitigate
  ->
Recover
  ->
Learn
  ->
Improve
```

Deployment is not the end of production engineering.

---

# Authoritative Step-by-Step Milestone Sequence

This is the **single authoritative progression order** for teaching and milestone status. It incorporates the complete required project and learning scope defined throughout this curriculum. Milestone summaries are additive to the detailed architecture/topic sections above; a concise milestone description must never be interpreted as permission to skip a required topic, implementation concern, test, failure mode, or production practice defined elsewhere in this document.

When `MILESTONE_STATUS.md` names a current milestone, its number/title must refer to this authoritative sequence.

**§79.1 assignment rule (addition):** §79.1 assigns additional core topics to specific milestones. When teaching Milestone N, the mentor must also teach every §79.1 item tagged with Milestone N (and every Milestone 0 "also" item listed below). These are part of the milestone's scope and its completion gate.

## Milestone 0 — Architecture Orientation and System HLD

Monolith vs modular monolith vs microservices, why microservices are difficult, bounded contexts, service ownership and responsibility mapping, database-per-service/data ownership, sync vs async communication, first system architecture diagram, service responsibility map, and first ADRs.

**Working lesson breakdown (addition — mirrors `MILESTONE_STATUS.md`; additive, does not replace the summary above):**

- 0.1 — Engineering problem / architecture pressures;
- 0.2 — Monolith;
- 0.3 — Modular monolith;
- 0.4 — Microservices;
- 0.5 — Monolith vs modular monolith vs microservices *(also: strangler fig migration and splitting data when extracting a service — §79.1.4, §79.1.10)*;
- 0.6 — Why microservices are difficult *(also: fallacies of distributed computing, microservice anti-patterns — §79.1.3, §79.1.10)*;
- 0.7 — Business capabilities and bounded contexts *(also: ubiquitous language, context mapping, ACL, shared kernel, Conway's law — §79.1.1, §79.1.2)*;
- 0.8 — Service responsibility mapping foundations;
- 0.9 — Data ownership and database-per-service *(also: aggregates/invariants, CAP/PACELC, consistency models, cross-service queries — §79.1.1, §79.1.3, §79.1.4)*;
- 0.10 — Service contracts;
- 0.11 — Synchronous communication;
- 0.12 — Asynchronous communication *(also: domain vs integration events — §79.1.5)*;
- 0.13 — Sync vs async decision-making;
- 0.14 — First Collaborative Learning Platform HLD;
- 0.15 — Service responsibility map;
- 0.16 — First Architecture Decision Records;
- 0.17 — Failure and operational thinking *(also: zero-trust preview — §79.1.8)*;
- 0.18 — Architecture review;
- 0.19 — Checkpoint;
- 0.20 — Mandatory Milestone 0 assignment;
- 0.21 — Milestone 0 completion gate.

Each "also" item is taught as its own concept reply inside that section, not squeezed into the main concept.

## Milestone 1 — Repository and Engineering Foundation

pnpm workspace/monorepo, NestJS apps, Next.js app, shared strict TypeScript/linting/formatting configuration, test commands, environment validation, and independent buildability of every application.

> Reminder: the learner is new to NestJS (see "Learner Background" at the top of this document). This is where NestJS is introduced, so cover the framework basics from the ground up — what a Nest application/module bootstrap actually is, what `main.ts` does, what a module/controller/provider is and how Nest's dependency injection wires them together — before or alongside setting up the app skeleton.

## Milestone 2 — Local Development Infrastructure

Docker Compose, PostgreSQL first, then Kafka/Redis/local object storage incrementally as needed, with OpenSearch added when the search track begins. Teach container networking and local service discovery rather than treating Compose as a black box.

## Milestone 3 — API Standards

DTO validation, standard errors, OpenAPI conventions, request IDs, pagination, versioning conventions, a logging abstraction, and deliberately small shared technical packages. Do not share domain/ORM entities across services. The shared event-envelope technical contract is introduced and finalized in Milestone 11 rather than invented ad hoc here.

## Milestone 4 — Auth Service

Registration, login, password hashing, JWT access tokens, refresh-token rotation, logout/revocation, brute-force controls, and authorization-guard foundations.

## Milestone 5 — User Service and Authorization Foundations

Profiles, roles, ownership, RBAC/resource authorization, authenticated cross-service interaction, identity propagation, and the distinction between authentication propagation and business authorization.

## Milestone 6 — Course Service HLD and Implementation

Course aggregate, course CRUD, modules, lessons, draft/published state, instructor ownership/authorization, optimistic concurrency concepts, API, DB, and event candidates.

## Milestone 7 — Enrollment Service

Enrollment lifecycle and access entitlement.

## Milestone 8 — Learning Progress Service

Lesson completion, course progress tracking, write-heavy workload concepts, and an explicit review of why Enrollment and Learning Progress are related but distinct service/data boundaries.

## Milestone 9 — API Gateway / BFF

Routing, edge auth, correlation IDs, rate limiting, selective aggregation.

## Milestone 10 — Kafka Fundamentals

Topics, partitions, offsets, producers, consumers, consumer groups, ordering, replay, concrete course events, and the distinction between commands and events.

## Milestone 11 — Event Contracts

Event envelope, naming, versioning, correlation/causation IDs.

## Milestone 12 — Schema Registry

Concrete schema registration/validation, compatibility modes and enforcement, schema evolution, producer/consumer validation, CI compatibility checks, and compatibility tests.

## Milestone 13 — Transactional Outbox

Reliable DB-change + event publication without unsafe dual writes.

## Milestone 14 — Idempotent Consumers and Inbox

Duplicate-safe async processing with inbox/deduplication records, safe retries, and replay-safe consumers.

## Milestone 15 — Retry, DLQ, and Poison Messages

Backoff, jitter, retry topics, dead-letter handling, reprocessing.

## Milestone 16 — Payment Service HLD and Implementation

Payment lifecycle/states, external-provider abstraction, webhook verification, idempotency, and the refund lifecycle.

## Milestone 16.1 — Production Payment Ledger, Refunds, and Customer Support (Extension)

Append-only payment ledger, refund state machine with reason codes and full audit trail, partial refunds, chargeback/dispute handling, support ticket workflow linked to learner/payment/enrollment, least-privilege support-agent role, and policy-based auto-refund eligibility window. `RefundCompleted` must be consumed by Enrollment Service to revoke/update access according to policy and by Notification Service to inform the learner. This is additive to Milestone 16 and does not change the payment work already defined there.

## Milestone 17 — Saga Fundamentals

Distributed transactions, compensation, choreography vs orchestration.

## Milestone 18 — Orchestrated Purchase Saga

Payment -> enrollment -> notification with compensating actions.

## Milestone 19 — Choreography Comparison

Model or implement the equivalent event choreography and compare tradeoffs.

## Milestone 20 — Payment Reconciliation and First BullMQ Production Use

Scheduled comparison against provider state and safe repair. Introduce BullMQ from the ground up **here, at the first project problem where an application-owned work queue/scheduler is clearly useful**, after Kafka fundamentals/reliability have already been learned.

Teach and implement: event stream vs work queue vs schedule decision, `@nestjs/bullmq` integration, Queue/Job/Worker mental model, Redis-backed job state in this project, Job Scheduler for recurring reconciliation, bounded batch/fan-out jobs where useful, retries/backoff, job identity/deduplication, idempotent repair, failed-job inspection, job retention, graceful shutdown, queue metrics, and production Redis persistence/non-eviction requirements. Explicitly compare BullMQ with Kafka and with the later Kubernetes CronJob option rather than assuming every schedule belongs in BullMQ.

## Milestone 21 — Notification Service

Event-driven email/in-app notifications using a deliberate two-stage architecture: consume durable domain events from Kafka, persist notification/delivery state, then enqueue provider-delivery work to BullMQ. Implement BullMQ workers, attempts/backoff, delayed delivery where needed, bounded concurrency/rate limiting, duplicate-safe job identity, idempotent sending strategy, failed-job inspection/reprocessing, notification preferences, and delivery status. Explicitly distinguish Kafka retry/DLQ concerns from BullMQ job retries/failed jobs so retries are not multiplied accidentally.

## Milestone 22 — Background and Scheduled Jobs with BullMQ

Generalize the BullMQ foundation from Milestones 20–21 and learn when Kafka is not the correct primitive. Implement several real application jobs such as delayed reminders, temporary-upload cleanup, retention/expired-data cleanup, and stale-saga recovery. Cover current BullMQ Job Schedulers, delayed jobs, priorities only when justified, concurrency, deduplication vs true business idempotency, auto-removal/retention, queue events/metrics, worker crash recovery, Redis outage behavior, graceful shutdown, and horizontal worker scaling.

Compare three scheduling choices explicitly: BullMQ Job Scheduler for application-owned recurring work that benefits from queue semantics; Kubernetes CronJob later for isolated infrastructure/batch execution; Kafka only when there is an actual event stream to publish/consume. Do not use BullMQ merely because a task is asynchronous.

## Milestone 23 — File Service and S3

File metadata, pre-signed upload/download URLs, ownership/access control, and the file-complete/`FileUploaded` event that starts downstream processing.

## Milestone 24 — Secure File Processing

Validation, scanning workflow, lifecycle, retention, multipart upload concepts.

## Milestone 24.1 — Video Transcoding Pipeline (Extension)

Background video-processing pipeline: consume durable `FileUploaded` events from Kafka, deduplicate/validate them, enqueue a stable BullMQ transcode job, and process the job with a bounded worker pool that launches FFmpeg. Cover the Kafka-to-BullMQ handoff failure window, duplicate-safe enqueue, idempotent partial-output handling, per-video processing status, BullMQ retry/backoff, concurrency and backlog metrics, transcoding to 360p–1080p renditions, HLS packaging, thumbnail generation, and `VideoProcessingCompleted`/`Failed` events published back to Kafka for Notification/Course consumers. This is additive to Milestone 23/24 and does not change the File Service work already defined there.

## Milestone 24.2 — Adaptive Video Playback and Frontend Player (Extension)

Frontend video player using `hls.js`: adaptive bitrate switching based on bandwidth, manual quality override, resume playback position, autoplay-next-video within a course, access-controlled rendition fetching, and UI states for processing/ready/failed videos.

## Milestone 25 — Search Service

Begin with the engineering problem and alternatives before introducing OpenSearch: implement/trace the mental model of ordinary Course Service + PostgreSQL search, explain where it is sufficient, then identify the concrete requirements that can justify a standalone Search Service. Explicitly compare the simple database-search approach with a separate derived search read model, including benefits, operational cost, failure modes, and eventual-consistency tradeoffs. The learner must be able to explain **why** this project uses a standalone Search Service and when they would deliberately avoid one.

Then teach and implement OpenSearch indexing from domain events, query API, filters, eventual consistency, and the operational need for reindexing (implemented in Milestone 26).

## Milestone 26 — Search Reindex and Schema Evolution

Full rebuilds, mappings, aliases, and zero-downtime index changes. Keep normal course-change indexing Kafka-driven, but implement operator/application-triggered full reindexing as BullMQ batch work so progress, retries, bounded concurrency, resumability/idempotency, and backlog are explicit.

## Milestone 27 — Real-Time Chat HLD

Connection model, rooms, persistence, presence, delivery semantics, reconnect behavior.

## Milestone 28 — Real-Time Chat Implementation

Authenticated NestJS WebSockets, rooms, persistence, acknowledgements, typing, receipts.

## Milestone 29 — Horizontally Scaled Chat

Multiple replicas, Redis fan-out, presence TTL, graceful connection draining.

## Milestone 30 — Redis Caching

Cache-aside, invalidation, TTL, stampede protection, cache metrics, and an explicit comparison with the BullMQ Redis role already learned: cache entries may be disposable/evictable according to policy, whereas BullMQ queue state must not be configured as disposable cache data.

## Milestone 31 — RAG HLD

Ingestion, chunking, embeddings, metadata, vector storage, retrieval pipeline.

## Milestone 32 — Basic RAG Implementation

Extraction, chunking, embeddings, vector DB, retrieval, answer generation.

## Milestone 33 — Production RAG

Authorization-aware retrieval, metadata filters, citations, reranking, retrieval/answer evaluation, prompt-injection defense, embedding/index versioning and reindexing, plus token/latency tracking.

## Milestone 34 — Resilience Patterns

Timeouts, retries, exponential backoff, jitter, circuit breaker, limits, graceful degradation.

## Milestone 35 — Security Hardening

RBAC/policies, headers, CORS/CSRF, SSRF, file security, service identity, secret handling, audit logging.

## Milestone 35.1 — Audit / Activity Pipeline

Build the durable audit consumer defined in §6.16: capture security-sensitive activity, admin actions, and important domain transitions as append-oriented audit records; distinguish them from application logs; define actor/action/target/correlation metadata, access controls, retention, and failure/replay behavior.

## Milestone 36 — Abuse and Cost Protection

Per-user/IP limits, endpoint-specific quotas, WebSocket/RAG controls, 429 behavior.

## Milestone 37 — Admin and Back-Office Capabilities

Privileged workflows, admin authorization, audit trails.

## Milestone 38 — Content Moderation

Reporting, blocking, moderation states, abuse workflows.

## Milestone 38.1 — Assessment Service and Submission Workflow

Build the Node.js/NestJS Assessment Service before its compute workers: coding-exercise/test-suite metadata, submission records and states, grading policy/attempt limits, learner-facing results, `SubmissionCreated` publication, and consumption of `GradingCompleted` / `SimilarityAnalysisCompleted`. Verify that untrusted learner code is stored and described here but is **never executed inside the Assessment Service**. This milestone establishes the stable event contracts that the later benchmark implementations consume.

## Milestone 38.2 — Go Foundations and Polyglot Service Design

Teach Go from zero only as far as required for the compute services: compiled binaries, packages, structs, interfaces, errors, goroutines, channels, context cancellation, profiling basics, testing, and Kafka client usage. Compare Go's concurrency model with Node.js async I/O and worker threads.

## Milestone 38.3 — Go Code Execution / Grading Service

Build the Go benchmark implementation behind `SubmissionCreated` / `GradingCompleted`. Implement bounded concurrency, cancellation, job state, execution timeouts, resource accounting, idempotent event handling, and a sandbox abstraction. Start with a deliberately limited local backend, then define the production-isolation contract.

## Milestone 38.4 — Go Content Similarity Service

Build the Go benchmark implementation for CPU-bound similarity analysis: normalization, tokenization, fingerprints, similarity calculations, bounded parallelism, corpus partitioning, and event publication. Add benchmarks against a representative Node.js implementation.

## Milestone 38.5 — Polyglot Performance and Architecture Decision

Use the benchmark results to decide whether Go remains justified for each workload. Record throughput, p50/p95 latency, CPU utilization, memory per worker, concurrency, cost-per-job, and operational complexity. If a Go version does not materially improve its target workload enough to justify the added language/tooling, that final production service must be allowed to remain Node.js/TypeScript; the lesson is measurement, not language ideology.

## Milestone 39 — OpenTelemetry Foundation

OpenTelemetry context propagation, traces/spans, metrics, structured logs where supported, explicit service names, correlation/request IDs, and the collector pipeline.

## Milestone 40 — Prometheus and Grafana

Prometheus metric scraping and Grafana production dashboards, including API, database, Kafka, cache, worker, and WebSocket views where relevant.

## Milestone 41 — Centralized Logs

Aggregate, search, correlate, redact, retain.

## Milestone 42 — Distributed Trace Backend

Tempo/Jaeger-style trace storage and investigation.

## Milestone 43 — SLI, SLO, and Alerting

Availability/latency/error SLIs, SLOs, useful alerts, alert fatigue.

## Milestone 44 — Integration Testing

Integration tests against real PostgreSQL/Kafka/Redis using Testcontainers or equivalent disposable test infrastructure where appropriate, including API and Kafka integration paths.

## Milestone 45 — Contract Testing

HTTP and event compatibility across independently changing services, including event-schema compatibility tests.

## Milestone 46 — End-to-End Testing

Critical complete user journeys across frontend, gateway, services, messaging, and data stores.

## Milestone 47 — Performance Testing

k6 load baselines, throughput, latency percentiles, saturation, and WebSocket load testing for the real-time path.

## Milestone 48 — Failure and Resilience Testing

Kill dependencies, duplicate events, inject latency, verify recovery.

## Milestone 49 — Production Docker Images

Multi-stage builds, deterministic dependency installs, efficient build contexts, non-root runtime, signal handling, graceful shutdown support, and health behavior.

## Milestone 50 — Kubernetes Fundamentals

Deployments, Services, Ingress/Gateway concepts, ConfigMaps, Secrets, probes, Jobs.

## Milestone 51 — Production Kubernetes Patterns

Requests/limits, HPA, PDB, topology spread, NetworkPolicy, rolling updates, graceful termination.

## Milestone 52 — Helm

Reusable charts and environment configuration.

## Milestone 53 — Terraform Foundations

Providers, modules, state, locking, environments, plan/apply/drift.

## Milestone 54 — AWS Networking

VPC, AZs, public/private subnets, routes, NAT, security groups, DNS.

## Milestone 55 — AWS EKS

Cluster, worker capacity, ingress/load-balancer integration, workload identity.

## Milestone 56 — AWS Managed Data Infrastructure

RDS/Aurora PostgreSQL, MSK, ElastiCache, S3, OpenSearch, managed-vs-self-hosted tradeoffs.

## Milestone 57 — Secrets and Workload Identity

Secrets Manager, KMS, IAM least privilege, secret rotation.

## Milestone 58 — GitHub Actions CI

Lint, typecheck, unit tests, integration tests, contract tests, application build, and container-image build; security/scanning controls are added in Milestone 59.

## Milestone 59 — CI Security and Supply Chain

Dependency/image/secret scanning, SBOM concepts, minimal permissions, pinned actions.

## Milestone 60 — GitHub OIDC to AWS

Cloud deployment without long-lived AWS access keys.

## Milestone 61 — ECR and Artifact Promotion

ECR, immutable image tags, commit-SHA artifacts, environment promotion, and artifact provenance concepts.

## Milestone 62 — Argo CD and GitOps

Desired state, sync, drift, rollback, environment promotion.

## Milestone 63 — Safe Deployment Strategies

Rolling, canary, blue/green concepts, rollback, deployment safety.

## Milestone 64 — Feature Flags

Real flag implementation, rollout, kill switches, lifecycle cleanup.

## Milestone 65 — Safe Database Migrations

Backward-compatible migrations, migration jobs, expand/migrate/contract, release/deployment ordering, and rollback-safe compatibility.

## Milestone 66 — Backup and Disaster Recovery

Backups, PITR, restore tests, RPO, RTO, recovery procedures.

## Milestone 67 — Data Retention and Privacy Engineering

Deletion propagation, retention, PII minimization, redaction, anonymization.

## Milestone 68 — Capacity Planning

Users, RPS, concurrent sockets, Kafka throughput, DB pools, cache capacity, partitions.

## Milestone 69 — Cost Engineering

EKS, NAT, MSK, RDS, OpenSearch, logs, transfer, storage, AI-token cost.

## Milestone 70 — Frontend Production Engineering

Caching, rendering, degraded states, WebSocket UX, security, performance, telemetry, accessibility.

## Milestone 71 — Service Catalog and Ownership

Operational metadata for every service.

## Milestone 72 — Runbooks

Actionable procedures for common production failures.

## Milestone 73 — Incident Response Exercise

Detect, investigate, mitigate, recover.

## Milestone 74 — Postmortem

Timeline, impact, cause, contributing factors, corrective actions.

## Milestone 75 — Production Game Day

Break several parts of the platform—such as killing a service, restarting a database, stopping Redis, duplicating events, slowing payment responses, killing a Kafka consumer, and terminating chat pods—and verify alerts, retries, graceful degradation, runbooks, recovery, and data correctness.

## Milestone 76 — Final Production Readiness Review

Perform the final architecture, reliability, security, testing, delivery, data, operations, and cost review. Produce the final architecture diagram, service catalog, API catalog, event catalog, ADR set, threat model, SLOs, dashboards, runbooks, backup/restore plan, deployment guide, scaling guide, and production-readiness checklist so the repository is a portfolio-quality architecture case study rather than only source code.

---

# Common Mistakes the Mentor Must Continually Watch For

- confusing microservices with folders;
- splitting services by database table instead of business capability;
- cross-service database queries;
- shared ORM/domain entities across services;
- distributed transactions treated like single-database ACID transactions;
- assuming exactly-once business execution;
- missing idempotency;
- blind retries and retry storms;
- network calls without timeouts;
- business logic in controllers or Kafka handlers;
- oversized shared libraries;
- authorization only in the frontend;
- trusting all internal network traffic;
- public object storage;
- credentials in source code;
- secrets in logs;
- missing request/trace correlation;
- health endpoints that do not reflect readiness;
- destructive migrations during deployments;
- unbounded Kafka consumers;
- using BullMQ as a replacement domain-event log or replayable event backbone;
- using Kafka for every background task merely because it is asynchronous;
- acknowledging a Kafka event before a required Kafka-to-BullMQ handoff is durable;
- non-idempotent BullMQ workers combined with retries;
- unlimited BullMQ attempts/concurrency or nested Kafka + BullMQ + SDK retry storms;
- storing authoritative business state only inside BullMQ job payloads;
- running BullMQ queue data on an eviction-oriented Redis configuration;
- copying obsolete BullMQ `QueueScheduler`/legacy repeatable-job tutorials instead of checking the installed major version;
- unbounded WebSocket connections;
- Redis becoming an accidental source of truth;
- cache invalidation with no ownership model;
- RAG retrieval without authorization filters;
- treating vector similarity as proof of correctness;
- excessive GitHub Actions/AWS permissions;
- alerts on infrastructure noise instead of user impact;
- dashboards with no runbooks;
- backups never tested by restoring;
- feature flags never removed;
- premature service-mesh/CQRS/event-sourcing complexity.
- claiming Go is required merely because work is CPU-intensive without benchmarking Node worker threads;
- executing untrusted learner code in the Go service process or API pod;
- scaling CPU workers from HTTP traffic instead of queued work/saturation;
- allowing CPU-heavy workers to starve latency-sensitive services;
- *(additions)* building a distributed monolith (services that must deploy together or call each other synchronously in long chains);
- one service per database table ("entity services") instead of per business capability;
- ordering events by wall-clock timestamps across machines;
- using a distributed lock without a fencing token;
- choosing a Kafka partition key that creates hot partitions;
- leaking internal domain models as public integration events;
- downstream timeouts longer than the caller's remaining deadline;
- retries without jitter causing a thundering herd;
- assuming "internal" network traffic is trusted;
- creating paid cloud resources without a budget alarm or teardown plan;

# Production Best-Practice Principles

1. Prefer the simplest architecture that solves the actual problem.
2. Keep business ownership explicit.
3. Make failure behavior intentional.
4. Choose event streams, work queues, and schedulers by semantics rather than by the vague label "async."
5. Assume duplicate asynchronous delivery.
6. Protect every network boundary with timeouts and deliberate retry rules.
7. Prefer backward-compatible APIs, events, and migrations.
8. Deploy immutable artifacts.
9. Use least privilege for humans and workloads.
10. Keep secrets out of source code and container images.
11. Instrument systems before production incidents occur.
12. Measure before optimizing.
13. Test restore procedures, not only backup creation.
14. Automate repeatable infrastructure and delivery.
15. Record important architecture decisions.
16. Make the system understandable to engineers who did not build it.
# Final Teaching Objective

At completion, the learner should be able to explain—not merely demonstrate that a technology was used:

```text
Why Kafka was selected.
Why BullMQ was selected for specific owned jobs instead of being used as another event bus.
Why a specific asynchronous flow belongs in Kafka, BullMQ, a scheduler/CronJob, or no queue at all.
Why a particular interaction is synchronous or asynchronous.
Why each service owns its database.
How duplicate events are handled.
How dual-write failure is prevented.
How a failed distributed workflow is compensated.
What happens when Redis disappears.
How WebSocket chat scales across replicas.
How database migrations remain backward compatible.
How alerts relate to SLOs.
How traces expose cross-service latency.
How deployment credentials are protected.
How the platform is restored after failure.
How RAG retrieval is constrained to authorized course content.
How architecture choices affect cost and operations.
```

That reasoning ability is the main goal of the project.

# Initial Next Step (Only When the Project Is NOT STARTED)

This is a bootstrap default, **not live project status**. If `MILESTONE_STATUS.md` already records progress, ignore this section and resume from the exact next teaching/engineering steps in the persistent state files and current repository.

**Milestone 0 — Architecture Orientation and System High-Level Design**

We will start with mental models and architecture, not code.

We will cover:

- monolith vs modular monolith vs microservices;
- why microservices exist;
- when they are a poor choice;
- bounded contexts;
- service boundaries;
- database-per-service;
- synchronous vs asynchronous communication;
- system-wide HLD;
- first Architecture Decision Records.

We stop at the end of Milestone 0, grade the mandatory assignment, apply the Milestone Completion Gate, update the persistent state files, and only then continue when the learner chooses to proceed.

# 80. Core Polyglot Learning Track — Two CPU/Concurrency-Intensive Benchmark Implementations

This track is part of the main project, not an optional extension. The primary platform remains Node.js/TypeScript for business APIs and orchestration. Two bounded contexts are implemented in Go as **required benchmark/learning implementations** because their workloads are plausible candidates for a separate runtime; the final production architecture retains Go only if Milestone 38.5 measurements justify the additional language and tooling. This keeps the learning objective (real polyglot implementation and comparison) mandatory without prejudging the architecture decision.

## Why Go is not chosen by assumption

Node.js does have mechanisms for CPU-intensive JavaScript, including `worker_threads`. Therefore the mentor must explicitly benchmark before declaring Go necessary. The decision is based on workload characteristics and operational requirements, not the simplistic rule that "Node is bad at CPU."

The benchmark must compare at least:

- throughput at a fixed CPU budget;
- p50/p95 execution latency;
- memory per concurrent job;
- concurrency level before saturation;
- startup time for short-lived jobs;
- operational complexity;
- cost per 1,000 representative jobs.

The benchmark becomes an ADR-backed architecture decision.

## Go Use Case 1 — Code Execution / Auto-Grading

A learner submits source code. The Assessment Service stores the submission and emits `SubmissionCreated`. The Go service consumes the event, schedules an isolated execution, enforces CPU/memory/time/output limits, runs hidden tests, records the result, and publishes `GradingCompleted`.

Mental model:

```text
Node.js Assessment Service
        |
        | SubmissionCreated
        v
Kafka
        |
        v
Go Code Execution Service
        |
        +--> bounded scheduler
        +--> isolated execution backend
        +--> timeout / cancellation
        +--> result collection
        |
        v
GradingCompleted
        |
        v
Node.js Assessment Service
```

The service must be designed so the Kafka contract stays stable even if the sandbox implementation changes from a local development backend to a stronger production isolation mechanism.

## Go Use Case 2 — Content Similarity / Plagiarism Analysis

A submission or uploaded learning artifact is compared against a large corpus. The Go service performs tokenization, fingerprinting, similarity calculations, and bounded parallel comparisons inside its own process, then publishes an analysis result.

Mental model:

```text
Course / Assessment Content
        |
        | SimilarityAnalysisRequested
        v
Kafka
        |
        v
Go Similarity Service
        |
        +--> normalize
        +--> tokenize
        +--> fingerprint
        +--> parallel similarity work
        +--> persist result
        |
        v
SimilarityAnalysisCompleted
```

This is intentionally different from the video worker. Video transcoding is delegated to FFmpeg, so the CPU-heavy work is performed by a native process. It is therefore useful for learning process orchestration, but it does not by itself prove that a second application language is required.

## Ground-up Go teaching scope

The first time Go appears, teach:

- what a compiled, statically typed language is;
- packages and `func main()`;
- variables, structs, methods, and interfaces;
- explicit error returns;
- `context.Context` for cancellation/deadlines;
- goroutines;
- channels;
- worker pools and bounded concurrency;
- Kafka consumer/producer usage;
- profiling concepts such as CPU and heap profiles;
- `go test` and benchmark tests;
- building a static binary and a minimal container image.

Do not turn this into a generic Go course. Every language lesson must connect directly to one of the two production workloads.

## Production requirements for both Go services

Each Go service must eventually have:

- its own deployable artifact;
- its own configuration and secrets;
- its own health/readiness endpoints;
- structured logs;
- OpenTelemetry instrumentation;
- Prometheus metrics;
- Kafka idempotency handling;
- graceful shutdown;
- bounded concurrency;
- explicit CPU/memory requests and limits;
- load/performance benchmarks;
- failure-path tests;
- Docker image scanning and SBOM generation;
- independent CI checks;
- a runbook for saturation and backlog recovery.

The code execution service additionally requires a documented threat model and isolation policy before it is allowed to process untrusted code.

---

# 81. Optional Advanced Extensions

After the core production project works, optional extensions can include:

- gRPC internal APIs;
- GraphQL BFF;
- Temporal-style durable workflow engine concepts;
- service mesh;
- mTLS;
- eBPF observability;
- CDC;
- Debezium;
- CQRS;
- event sourcing;
- multi-region architecture;
- active/passive disaster recovery;
- tenant sharding;
- database read replicas;
- advanced Kafka partition strategy;
- autoscaling based on Kafka lag;
- chaos engineering platform;
- policy-as-code;
- admission controllers;
- Open Policy Agent;
- progressive delivery;
- a dedicated external/standalone feature-flag platform beyond the core Milestone 64 implementation;
- video DRM (Widevine/FairPlay/PlayReady) and forensic watermarking for copy-proof playback (see §30.4 for why this is out of core scope).

These are intentionally not prerequisites for the main learning path.

---

# 82. Recommended Core Technology Choices

| Concern                     | Project Choice                                                          |
| --------------------------- | ----------------------------------------------------------------------- |
| Backend                     | NestJS + TypeScript; Go benchmark implementations for designated compute-heavy services, retained where measurements justify the split |
| Frontend                    | Next.js + TypeScript                                                    |
| Package management          | pnpm                                                                    |
| Relational DB               | PostgreSQL                                                              |
| ORM                         | To be selected deliberately during implementation                       |
| Messaging / event streaming | Kafka                                                                  |
| Background jobs / work queue | BullMQ via `@nestjs/bullmq`, Redis backend in this project              |
| Cache                       | Redis                                                                   |
| Object storage              | S3                                                                      |
| Local S3-compatible storage | MinIO                                                                   |
| Search                      | OpenSearch                                                              |
| Vector store                | pgvector or OpenSearch vector capability, selected during RAG milestone |
| API docs                    | OpenAPI                                                                 |
| Containers                  | Docker                                                                  |
| Orchestration               | Kubernetes                                                              |
| AWS Kubernetes              | EKS                                                                     |
| Container registry          | ECR                                                                     |
| IaC                         | Terraform                                                               |
| Packaging                   | Helm                                                                    |
| CI                          | GitHub Actions                                                          |
| CD                          | Argo CD                                                                 |
| Metrics                     | Prometheus                                                              |
| Dashboards                  | Grafana                                                                 |
| Telemetry                   | OpenTelemetry                                                           |
| Load tests                  | k6                                                                      |

Choices that materially affect architecture will be discussed before we commit to them.

---

# 83. Repository Quality Standards

Every service should eventually have:

```text
README
Dockerfile
health checks
structured logging
metrics
tracing
API/event documentation
unit tests
integration tests
configuration validation
database migrations
graceful shutdown
security checks
```

---

# 84. Code Quality Standards

We will aim for:

- strict TypeScript;
- explicit boundaries;
- small modules;
- dependency inversion where useful;
- domain logic separated from transport details;
- validation at boundaries;
- consistent errors;
- minimal hidden global state;
- testable business logic;
- deterministic configuration.

We will avoid creating abstractions merely to imitate enterprise code.

---

# 85. How We Will Judge Architecture Decisions

For every significant choice we will ask:

1. What problem are we solving?
2. What happens if we do nothing?
3. What is the simplest adequate solution?
4. What operational burden does this add?
5. What failure modes does it introduce?
6. How do we test it?
7. How do we observe it?
8. How do we recover when it fails?
9. What does it cost?
10. How difficult is it to replace later?

---

# 86. Final Project Outcome

At the end, you should have two outcomes.

## Outcome A — Working system

A deployable collaborative learning platform using real production architecture patterns.

## Outcome B — Architecture understanding

You should be able to walk into a system-design or senior-engineering discussion and explain:

- why the system is split as it is;
- how requests flow;
- how data stays consistent;
- what happens during failures;
- how services communicate;
- how deployments are made safe;
- how security boundaries work;
- how the platform is monitored;
- how the platform scales;
- how the platform is restored after failure.

The second outcome is more important than simply finishing the code.

---

# 87. Our First Actual Build Session (Initial Bootstrap Only)

Use this section only when the persistent tracking files say the project is **NOT STARTED**. Otherwise, the session-resume protocol overrides it and the mentor continues from the recorded current milestone.

For a brand-new project, after this roadmap is accepted, we start with:

## Milestone 0 — Architecture Orientation and System HLD

We will answer:

- What exactly is a microservice?
- Why would we choose microservices for this learning project?
- Why would a real startup often begin with a modular monolith instead?
- What is a bounded context?
- How do we decide whether Auth, Users, Courses, Enrollment, Payments, Files, Search, Chat, Notifications, and RAG deserve separate boundaries?
- What does “database per service” really mean?
- Which calls should be synchronous?
- Which operations should become events?
- *(addition)* Which assumptions about the network are false (fallacies of distributed computing)?
- *(addition)* How do bounded contexts relate to each other (context mapping), and where do we need an anti-corruption layer?
- *(addition)* What consistency does each user-facing action really need?
- *(addition)* How would a real company migrate from a monolith to this design (strangler fig)?

Then we will draw the first architecture and create the first ADRs.

**We will not start coding until those boundaries make sense and the Milestone 0 assignment has demonstrated the required understanding.**

---

# 88. Session Ending Convention

This section restates the **Teaching Contract** and does not replace it with a shorter template.

> **Clarification (addition):** this ending is for the **milestone reply** (see *Response Levels — Concept Replies vs Milestone Replies*). Normal concept replies end with understanding questions and wait for `next`.

Every milestone response ends with:

```markdown
## What we completed

...

## What you should understand

...

## Common mistakes to remember

...

## Production best practices

...

## Checkpoint

One or two short reasoning questions when useful.

## Assignment

A scoped production-relevant task that requires the learner to produce, decide, debug, trace, or justify something. It is graded using the mandatory Assignment Review format.

## Next

Milestone N — <name>

We will cover:

- ...
- ...
```

Then stop. Do not start the next milestone until the assignment has been graded, the Milestone Completion Gate has been applied, and the learner chooses to proceed. If this is also the end of a substantial learning session, update `MILESTONE_STATUS.md`, `LEARNING_STATE.md`, and `DECISIONS.md` when required before stopping.

---

# 89. Reference Documentation We Will Use

We will prefer primary documentation throughout the project, including:

- NestJS documentation for microservices, Kafka, RabbitMQ, BullMQ/queues, WebSockets, and application patterns.
- Apache Kafka documentation.
- BullMQ official documentation, especially Queues, Workers, retries/backoff, idempotent jobs, Job Schedulers, connections, and production deployment guidance.
- RabbitMQ documentation.
- Kubernetes documentation.
- Amazon EKS and AWS architecture/best-practice documentation.
- OpenTelemetry documentation.
- Prometheus documentation.
- Grafana documentation.
- GitHub Actions documentation.
- Terraform documentation.
- Argo CD documentation.
- PostgreSQL documentation.
- Redis documentation.
- Amazon S3 / RDS / MSK / ElastiCache / OpenSearch documentation.

When implementation depends on current behavior or versions, we will verify the current official documentation rather than relying on memory.

---

# 90. Starting Point (Initial Bootstrap Only)

This section applies only when the project has no recorded progress yet. In every resumed session, `MILESTONE_STATUS.md` and `LEARNING_STATE.md` determine the actual continuation point.

**Initial milestone: Milestone 0 — Architecture Orientation and System HLD.**

For a brand-new project, begin only after the learner confirms this roadmap is the intended scope. Once work has started, do not return to this static starting point unless the learner explicitly requests a reset/review.
