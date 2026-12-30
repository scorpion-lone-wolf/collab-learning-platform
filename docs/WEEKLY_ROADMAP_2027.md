# 10-Month Weekly Learning and Implementation Roadmap (2027)

> Requested by the learner on 2026-12-30. Target dates: 2027-01-01 through 2027-10-31 inclusive (43 full seven-day weeks plus a three-day final buffer). This is a pacing plan, not a replacement for MASTER_CURRICULUM.md or evidence of completion.

## Starting checkpoint

Milestone 0 → Phase 1 → Section 0.1 → Concept 7 — Availability (NOT STARTED). Concepts 1–6 verified, 6/15 (40% of Section 0.1 only); no section or milestone complete, code/infrastructure or runtime tests started. The learner explicitly clarified that Concept 7 has not started; any previously displayed explanation is not credited. Restart the concept from the beginning on 1 January, with meaning, uptime/downtime, 99.9%/99.99%, HA, redundancy, failover, planned/unplanned downtime, cost and measurement boundaries. Ask understanding questions, wait for answers and explicit next before Reliability.

## Pacing and scope

- Proposed planning assumption, not learner-confirmed availability: 6 study days per week, 4–5 hours/day (24–30 hours/week; approximately 1,032–1,290 hours across 43 full weeks); one rest day. The target is ambitious, not guaranteed. Reassess actual time and progress weekly.
- Full authoritative sequence 0–76, including all intermediate extension milestones (16.1, 24.1, 24.2, 35.1, 38.1–38.5), §79.1 core additions, §80 benchmark implementations and expanded mandatory topics are retained. §81 explicitly optional extensions are not prerequisites and remain outside this deadline unless separately agreed. The topic labels are summaries only; follow the authoritative curriculum's full scope, order and gates. Do not skip prerequisites to fit dates.
- Each week is a target, not permission to skip ahead. Study one concept per reply; normally 1–3 concept replies per session; ask and grade understanding questions, reinforce gaps, and wait for explicit next. Complete and grade every mandatory milestone assignment/gate before moving on. No coding before Milestone 0 passes. Consolidate every 3–4 milestones (including §79.1 transfer questions), and at explicitly assigned consolidation points.
- Use 4–5 days for new concepts and applicable incremental implementation, one or two for exercises, consolidation, verification, remediation and checkpoint review, one rest day. Split long sessions as needed. Practical engineering verification is continuous, not postponed to the testing weeks. Build only after prerequisites are understood, execute and record relevant actual tests, compare measured alternatives, and record blocked/deferred checks honestly.
- Local-first until AWS milestones 53+; paid resources only after explicit approval and verified budget alarms; follow cost guardrails, clean up billable resources, never claim unrun cloud tests passed.
- Every weekly review: compare planned vs actual milestones and concepts, grade outstanding checks/assignments, review code/test evidence and blockers, identify exact next teaching/engineering steps, revise future targets if needed. Never mark planned work complete automatically. Push documentation only when learner requests update. If behind, use available catch-up time or revise deadline with learner, never silently drop scope. Dates do not override the actual checkpoint.

## Weekly targets

| Week | Dates (2027) | Milestones / sections | Topics | Target evidence / deliverable |
| --- | --- | --- | --- | --- |
| 1 | 1 Jan–7 Jan | 0 §0.1 C7–11 | Availability, reliability, fault tolerance, data consistency, security | Verify concepts 7–11; start with Availability from zero. |
| 2 | 8 Jan–14 Jan | 0 §0.1 C12–15; §0.2 | Maintainability, operational complexity, cost efficiency, tradeoffs, monolith | Finish all 15 concepts; explain monolith. |
| 3 | 15 Jan–21 Jan | 0 §0.3–0.6 | Modular monolith, microservices, comparison, migration (strangler fig, branch by abstraction, data splitting), fallacies and anti-patterns | Compare options and failure consequences. |
| 4 | 22 Jan–28 Jan | 0 §0.7–0.10 | Business capabilities, bounded contexts, ubiquitous language, context mapping, Conway's law, responsibility mapping, data ownership, aggregates, invariants, CAP/PACELC, consistency models, cross-service queries, contracts | Draft boundaries and ownership reasoning. |
| 5 | 29 Jan–4 Feb | 0 §0.11–0.16 | Synchronous and asynchronous communication, domain/integration events, communication choices, first HLD, responsibility map, ADRs | Produce initial architecture artifacts and decisions only when justified. |
| 6 | 5 Feb–11 Feb | 0 §0.17–0.21 | Failure/operations thinking, zero-trust preview, review, checkpoint, mandatory assignment and completion gate | Pass Milestone 0; no implementation before this gate. |
| 7 | 12 Feb–18 Feb | 1–2 | TypeScript/NestJS/Next.js/pnpm foundations, monorepo, Twelve-Factor, service golden path, Docker Compose, PostgreSQL, local infrastructure and discovery | Runnable local foundation with independent builds and basic checks. |
| 8 | 19 Feb–25 Feb | 3–4 | HTTP API standards, validation, errors, versioning, OpenAPI, authentication, password hashing, JWT, refresh/revocation | Test auth lifecycle and negative paths. |
| 9 | 26 Feb–4 Mar | 5–6 | User profiles, roles, ownership, authorization; Course Service, aggregate, modules, lessons, publish workflow | Verify access control, course lifecycle, concurrency. |
| 10 | 5 Mar–11 Mar | 7–9 | Enrollment, progress, gateway/BFF, API composition, chatty services; migration consolidation after 9 | Local learning flow; gateway and authorization checks. |
| 11 | 12 Mar–18 Mar | 10–12 | Kafka from zero, partitions/keys/hot partitions, ordering/replay, lag, compaction, clocks, event contracts, Schema Registry | Publish/consume validated events; compatibility tests. |
| 12 | 19 Mar–25 Mar | 13–15 | Transactional outbox, inbox, idempotent/version-aware consumers, retry, DLQ and poison messages | Run duplicate, out-of-order and failure/replay tests. |
| 13 | 26 Mar–1 Apr | 16 | Payment service, provider ACL, webhook verification, states and idempotency | Test payment states, duplicates and provider errors using sandbox/fakes. |
| 14 | 2 Apr–8 Apr | 16.1 | Payment ledger, partial refunds, chargebacks, support workflow, policy-based refunds, access revocation events | Verify ledger, refunds and support authorization; track downstream integration until dependencies exist. |
| 15 | 9 Apr–15 Apr | 17–19 | Distributed transactions, 2PC tradeoffs, saga, compensation, purchase orchestration, choreography; CQRS/event sourcing concepts after 19 | Verify purchase/compensation and compare both coordination styles. |
| 16 | 16 Apr–22 Apr | 20 | Reconciliation and BullMQ from zero, queue/job/worker, scheduled repair, Redis queue durability | Core microservices checkpoint (0–20): local event-driven system with evidence. |
| 17 | 23 Apr–29 Apr | 21–22 | Notification service, Kafka-to-BullMQ handoff, delivery retries; scheduled/delayed jobs, worker scaling, locks/leader election/fencing | Test notifications, job retries, crash recovery and duplicate-safe work. |
| 18 | 30 Apr–6 May | 23–24 | File service, S3-compatible local storage, signed URLs, authorization, validation/scanning, multipart and retention | Secure upload/download and processing tests. |
| 19 | 7 May–13 May | 24.1–24.2 | FFmpeg transcoding, HLS, bounded workers, adaptive playback, access-controlled video player | Verify processing, retry, playback and access control. |
| 20 | 14 May–20 May | 25–26 | PostgreSQL search comparison, OpenSearch event read model, filtering, BullMQ reindex, alias/schema evolution | Test indexing, eventual consistency and rebuild. |
| 21 | 21 May–27 May | 27–29 | Real-time chat design, WebSockets, rooms, authentication, persistence, presence, receipts, Redis fan-out and draining | Verify multi-instance chat, reconnect and delivery behavior. |
| 22 | 28 May–3 Jun | 30–32 | Redis caching, invalidation, stampede prevention; RAG design and basic implementation, embeddings/vector storage | Measure cache behavior; build local retrieval and answer path. |
| 23 | 4 Jun–10 Jun | 33–34 | Production RAG: access-aware retrieval, citations, evaluation, prompt-injection defense; resilience, deadlines, retries, bulkheads, backpressure and circuit breakers | Evaluate retrieval and authorization; inject dependency failures. |
| 24 | 11 Jun–17 Jun | 35–36 (incl. 35.1) | Security hardening, zero-trust, RBAC, audit/activity pipeline, abuse controls, quotas and cost protection | Verify security boundaries, audit replay and rate limits. |
| 25 | 18 Jun–24 Jun | 37–38.1 | Admin/back-office, moderation, assessment and submission workflows, grading contracts | Verify admin permissions, reporting, submission state; no untrusted code in API. |
| 26 | 25 Jun–1 Jul | 38.2 | Go foundations, packages, interfaces, goroutines/channels, cancellation, profiling, Kafka and Node comparison | Build and test Go foundations. |
| 27 | 2 Jul–8 Jul | 38.3 | Go code execution/grading benchmark, bounded concurrency, sandbox contract and timeouts | Test controlled local execution, isolation limitations, failure and cancellation. |
| 28 | 9 Jul–15 Jul | 38.4–38.5 | Go similarity analysis, parallelism, fingerprints, Node.js comparison, benchmark decision | Measure performance/cost and record evidence-based language choice. |
| 29 | 16 Jul–22 Jul | 39–40 | OpenTelemetry context, traces/spans, collector, Prometheus and Grafana, lag metrics | Instrument services and build dashboards. |
| 30 | 23 Jul–29 Jul | 41–43 | Centralized logs, trace backend, correlation, redaction, SLI/SLO and alerting | Verify trace/log correlation and meaningful alerts. |
| 31 | 30 Jul–5 Aug | 44–46 | Real-dependency integration tests, contract tests and end-to-end user journeys | Run integration, contract and E2E suites; fix failures. |
| 32 | 6 Aug–12 Aug | 47–48 | k6 load tests, latency/throughput, saturation, WebSocket scaling, failure injection, recovery | Record baselines, scaling comparisons and failure evidence. |
| 33 | 13 Aug–19 Aug | 49–50 | Production Docker images, Kubernetes from zero, deployments, services, discovery, config, probes and jobs | Build secure images and deploy locally to Kubernetes. |
| 34 | 20 Aug–26 Aug | 51–52 | Kubernetes production patterns, requests/limits, HPA, PDB, network policy, rolling updates, Helm | Verify scaling, rollout, termination and reusable charts. |
| 35 | 27 Aug–2 Sep | 53–54 | Terraform, state/modules/locking; AWS networking, VPC, subnets, routes, NAT, security groups | Review plans and budget safeguards; approved cloud work only. |
| 36 | 3 Sep–9 Sep | 55–57 | AWS EKS, managed data infrastructure, IAM/workload identity, Secrets Manager and KMS | Approved minimal AWS deployment and cleanup; verify least privilege. |
| 37 | 10 Sep–16 Sep | 58–61 | GitHub Actions CI, scanning/SBOM, OIDC, ECR and immutable artifact promotion | Run CI, verify security and artifact provenance. |
| 38 | 17 Sep–23 Sep | 62–64 | Argo CD/GitOps, safe deployments and rollback, feature flags | Exercise deployment, rollback and flag lifecycle. |
| 39 | 24 Sep–30 Sep | 65–67 | Safe database migrations, backups/PITR, restore/RPO/RTO, data retention/privacy | Test compatible migrations, restore and deletion propagation. |
| 40 | 1 Oct–7 Oct | 68–70 | Capacity planning, infrastructure/AI cost engineering, Next.js production frontend, accessibility and telemetry | Capacity/cost model and integrated frontend verification. |
| 41 | 8 Oct–14 Oct | 71–74 | Service catalog, ownership, runbooks, incident response and postmortem | Produce operational artifacts and run incident exercise. |
| 42 | 15 Oct–21 Oct | 75 | Production game day | Inject representative failures, verify alerts, recovery, correctness and runbooks. |
| 43 | 22 Oct–28 Oct | 76 | Final production readiness review | Reconcile deferred tests, verify integrated system and complete final portfolio artifacts/assignment. |
| 44 | 29 Oct–31 Oct | Buffer | Final catch-up, retests, portfolio walkthrough | Close actual outstanding gates if possible; report incomplete scope honestly. |

## New-chat startup

Read the latest default branch: MASTER_CURRICULUM.md (Context Loading Map), LEARNING_STATE.md, MILESTONE_STATUS.md, DECISIONS.md and this WEEKLY_ROADMAP_2027.md. State the actual milestone/phase/section/concept and current planned week/goal, compare actual progress against the calendar without skipping any unverified work, then resume only the recorded next concept when asked to continue. If the learner starts on 1 January 2027, Week 1 begins at Concept 7 — Availability, NOT STARTED. No other new concepts, assignments, implementation or architectural decisions are credited by this planning update.

Suggested prompt: Continue our Collaborative Learning Platform from the latest GitHub checkpoint and weekly roadmap. Tell me the current week and actual progress, then teach only the recorded next concept.
