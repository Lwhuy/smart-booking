# SmartBook Backend Implementation Plan

> **For agentic workers:** Use superpowers:subagent-driven-development or superpowers:executing-plans when implementation is authorized. Checkboxes track future work; no commits or deployment are authorized by this plan.

**Goal:** Deliver the authoritative booking API with demonstrable capacity, authorization, retry and lifecycle guarantees.

**Architecture:** Spring Boot modular monolith backed by PostgreSQL; FastAPI supplies untrusted language interpretations only. All capacity-changing paths share the approved transaction protocol. Durable notification intents are delivered after commit.

**Tech Stack:** Java, Spring Boot, Spring Security, JPA, Flyway, PostgreSQL, JUnit, Testcontainers, Docker Compose and GitHub Actions. Dependency versions must be selected and pinned in BE-01; no build files exist yet.

**Spec:** [Validation and decision register](../../research/2026-12-01-github-validation.md), PRD v2 and technical design v2 at repository root. Full baseline scope is retained; the four-week proposal remains unapproved.

## Global constraints

- Fixed generated slots; one booking consumes party_size seats of exactly one slot; party_size 1–20.
- Holds last 10 minutes. States: PENDING_PAYMENT, CONFIRMED, CANCELLED, EXPIRED, COMPLETED.
- UTC timestamptz; venue timezone Asia/Ho_Chi_Minh; injected Clock. Integer VND numeric(12,0), no floating-point pricing.
- Roles form a set; ownership checks server-side. Payment mocked; no card data.
- Flyway owns schema changes; Hibernate ddl-auto=validate. AI cannot write booking state.
- Parser total deadline 3 seconds; service must function with AI stopped.
- New or changed behavior in V01–V17 needs decision capture in BE-01 before implementation. Existing DOCX baselines remain authoritative until amended.

## Review focus

1. Same customer creates overlapping bookings on different resources: BE-06 synchronized race test.
2. Callback arrives at expiry or after cancellation: BE-07 state/clock race tests.
3. Provider closure or rule edit races with booking: BE-04 and BE-08 shared-lock tests.
4. Duplicate request arrives before first commit or after lost response: BE-06 parallel replay tests.
5. Process dies after commit before notification: BE-09 restart and deduplication tests.

## Paths and interfaces

Paths below are proposed new files unless stated otherwise. Java paths are relative to `backend-java/src/main/java/com/smartbook/`; tests use the matching package under `backend-java/src/test/java/com/smartbook/`. Split DTOs/classes into focused files within each package rather than one large controller.

Public DTOs are defined once in `contracts/openapi.yaml`; parser DTOs in `contracts/ai-search.schema.json`. FE/AI tasks consume these definitions. Proposed services: `BookingService.create(actorId, CreateBookingRequest, key): BookingResponse`, `PaymentService.applyCallback(actorId, paymentId, outcome, key): PaymentResponse`, `CancellationService.cancel(actorId, bookingId, CancelRequest): CancellationResponse`, `SearchService.search(SearchCriteria, PageRequest): SearchPage`. IDs use Java long and JSON integer; dates ISO-8601, instants carry offset, monetary values nonnegative integer VND. API field names use camelCase; SQL uses snake_case.

## BE-01 Freeze decisions and executable contracts

**Priority/dependencies:** P0; first. Owns V01–V17 decisions and cross-lane contract coordination.

**Files:** Create `contracts/openapi.yaml`, `contracts/ai-search.schema.json`, `contracts/fixtures/{booking,search,ai-search}/*.json`, `docs/decisions/booking-contracts.md`. Modify PRD section 19 and TRD section 21 only after approval.

**Produces:** Schemas for BookingResponse (id, slotId, partySize, status, totalPriceVnd, holdExpiresAt, paymentId), SearchCriteria (categoryId, date, timeFrom, timeTo, partySize, maxTotalPrice, lat, lng, radiusKm, minRating), ParseResult (criteria, missingFields), and `{code,message,details,alternatives?}` errors. Alternatives include slotId, score, components, explanation and relaxedConstraints.

- [ ] Review each decision in the report with the developer, including capacity semantics, lock hierarchy, late refund percentage, provider reductions, atomic replacement, accepted price, key retention/rejection behavior and AI language support. Record exact accepted values rather than inventing defaults.
- [ ] Specify all TRD section 11 endpoints plus missing logout/reset, venue/image handling and notification read contracts. Define provider-role provisioning and admin scope; no public role escalation. Freeze paging/range limits, status codes and safe error content.
- [ ] Define proposed booking fields `acceptedTotalPriceVnd` and `quoteVersion`; proposed `PRICE_CHANGED` response; cancel preview/acknowledgment and atomic replacement endpoint if accepted. Update both schemas and consumer fixtures together.
- [ ] Define internal `/parse` request `{text,referenceInstant,timezone,locale,categories}` and response ParseResult. Java owns clock/catalog; internal requests require service authentication. Define evening/weekend boundaries and ambiguous location behavior.
- [ ] Add contract validation script and run it on valid/invalid fixtures. Pass: invalid enum, extra parse field, decimal/negative VND and missing required fields fail; shared fixtures validate. BE-02 must wire this check into CI.

**Done:** All consequential decisions accepted or explicitly deferred with affected requirements listed; frontend/backend/AI agree on fixtures. Do not execute blocked downstream tasks with unresolved semantics.

## BE-02 Runnable foundation and migrations

**Priority/dependencies:** P0; BE-01 schema decisions. References V04, V05, V13.

**Files:** Create `backend-java/pom.xml`, Maven wrapper, `SmartBookApplication.java`, `config/ClockConfig.java`, `backend-java/src/main/resources/application.yml`, `backend-java/src/main/resources/db/migration/V1__baseline.sql`, `docker-compose.yml`, `.env.example`, `.github/workflows/ci.yml`, `foundation/MigrationIT.java` (test).

**Produces:** Pinned build/test commands, PostgreSQL service, injected Clock, Flyway schema matching TRD tables plus accepted outbox/quote/idempotency changes.

- [ ] Write MigrationIT for empty DB migration, seed upgrade, ddl-auto validation, citext extension, FK history preservation, rating 1–5, positive party_size ≤20, time order and nonnegative money.
- [ ] Implement migrations and focused entities. Enforce scoped idempotency uniqueness, one review per booking, unique payment reference and accepted notification deduplication constraint. Avoid storing BLOCKED capacity as a value that violates the positive-capacity constraint.
- [ ] Add health checks, Compose startup and deterministic seeds for one provider/customer, one service/slot, plus unavailable scenarios with at least three feasible alternatives.
- [ ] Run `cd backend-java && ./mvnw verify -Dtest=MigrationIT -Dsurefire.failIfNoSpecifiedTests=false`; then `docker compose up --build --wait`. Pass: migration/validation succeeds and API/database become healthy. These commands become available only through this task.
- [ ] Configure Maven unit and integration test discovery so `./mvnw verify` actually runs both `*Test` and `*IT`, including PostgreSQL race tests; fail CI on empty expected suites. Wire backend verify and contract checks into CI; later lanes extend it. Record approved Java/PostgreSQL/tool versions and one-command setup in README.

## BE-03 Accounts roles preferences and authorization

**Priority/dependencies:** P0; BE-02. Covers FR-1, BR-04/16, V12/V15.

**Files:** Create `auth/{AuthController,AuthService,SecurityConfig,UserRepository}.java`, preference DTO/service, password-reset support, `auth/AuthIT.java` and `auth/OwnershipIT.java` tests.

**Interfaces:** Produces authenticated actor identity and role set for all services; consumes BE-01 account/reset/logout contracts.

- [ ] Write tests for case-insensitive duplicate email, invalid password, expired token, unauthorized nested resource lookup, registration role injection and reset token expiry/replay. Ensure responses never return password hashes.
- [ ] Implement BCrypt cost ≥10, server JWT validation, approved logout/reset behavior and role provisioning. Implement GET /me and PUT /me/preferences with bounded budgets/distance and known category IDs.
- [ ] Apply restricted CORS and login/parse rate limits without requiring Redis for booking correctness. Keep secrets and personal data out of logs.
- [ ] Run `./mvnw verify -Dtest=AuthIT,OwnershipIT -Dsurefire.failIfNoSpecifiedTests=false` from backend-java. Pass: all negative cases refuse access and legitimate customer/provider role combinations work.

## BE-04 Catalog schedules and safe slot generation

**Priority/dependencies:** P0; BE-01–BE-03. Covers FR-2, EC-02/04, V02/V07/V12/V13.

**Files:** Create `catalog/{CatalogController,CatalogService}.java`, `schedule/{SlotGenerator,ScheduleService,ScheduleController}.java`, repositories/DTOs and tests `schedule/{SlotGeneratorTest,ScheduleMutationIT}.java`.

**Interfaces:** `SlotGenerator.generate(resourceId, fromDate, toDate): GenerationResult`; provider APIs from BE-01; publishes immutable bookable slot IDs for BE-05/06.

- [ ] Write tests for 22:00–01:00 wrapping, adjacent intervals, duplicate/overlapping rules, repeated generation, partial closure, zero override, multiple overrides and offset-shifted server clock. Assert no duplicate or overlapping OPEN slots per resource.
- [ ] Implement venue/service/resource ownership, integer price units, approved image handling, rules, exceptions and rolling horizon. Validate service provider owns selected venue. Use the approved resource-lock protocol for regeneration and all writers that compete with it.
- [ ] Preserve booked slot times, IDs and rule history during rule replacement or service changes. Define deletion/deactivation through BE-01 decisions, not cascade shortcuts.
- [ ] Add provider/booking race test using BE-06 when available: closure commits with no surviving prohibited active booking; losing booking receives safe error. Cancellation/refunds delegate to BE-08.
- [ ] Run `./mvnw verify -Dtest=SlotGeneratorTest,ScheduleMutationIT -Dsurefire.failIfNoSpecifiedTests=false`. Pass: generation and history invariants hold with real PostgreSQL for mutation tests.

## BE-05 Search availability and price review

**Priority/dependencies:** P0; BE-04. Covers FR-3, BR-05/13, V06/V10/V14.

**Files:** Create `search/{SearchCriteria,SearchService,SearchController,AvailabilityQuery}.java`, catalog detail/quote DTOs and `search/{SearchIT,PriceQuoteIT}.java` tests.

**Consumes/produces:** BE-01 SearchCriteria → SearchPage and slot availability; detail/review returns quoteVersion and authoritative total for proposed accepted-price contract.

- [ ] Write repository tests for party size, live holds, blocked slots, total PER_PERSON/PER_BOOKING price, date/time overlap, rating, coordinates/distance, inactive services and stable page ordering.
- [ ] Implement bounded queries and Haversine with bounding prefilter; share live-hold predicate with booking logic. Return venue timezone and snapshot semantics. Empty preferences do not eliminate valid results.
- [ ] Implement quote generation/version comparison inputs; ensure Java pricing remains integer throughout and numeric(12,0) overflow is rejected. Do not accept a client total as the computed charge.
- [ ] Run `./mvnw verify -Dtest=SearchIT,PriceQuoteIT -Dsurefire.failIfNoSpecifiedTests=false`. Pass: no known infeasible slot survives exact filtering; seed queries return expected IDs and totals.

## BE-06 Transactional booking and retry safety

**Priority/dependencies:** P0; BE-03–BE-05. Covers FR-4, BR-01/02/09/13/14, EC-01/03/05/07/09, V01–V04/V06.

**Files:** Create `booking/{BookingService,BookingController,BookingLockCoordinator,BookingRepository}.java`, `common/IdempotencyService.java`, `booking/{BookingRaceIT,IdempotencyIT,BookingPriceIT}.java` tests.

**Interfaces:** `create(actorId, request, key)` returns BE-01 BookingResponse; writes booking, pending mock charge, audit event and idempotency response atomically. Alternatives are added after rejected transaction by BE-10.

- [ ] Write synchronized PostgreSQL tests: 50 distinct customers request one seat each against five free seats; exactly five holds, 45 UNAVAILABLE, zero oversell/500. Then mixed parties assert aggregate safety without assuming exact fill.
- [ ] Write same-customer/different-slot race, concurrent identical-key replay, changed-body mismatch, keys shared across accounts and retry after lost committed response. Assert one booking/event/charge for successful replay.
- [ ] Implement READ COMMITTED shared lock hierarchy accepted in BE-01. After acquiring locks, re-read slot/schedule/live capacity and customer overlap, recheck idempotency before conflict checks, compare quote and compute server total. Persist PENDING_PAYMENT with now +10 minutes.
- [ ] Ensure transaction rollback leaves no booking, charge, event or key response on internal failure. Define committed business-rejection replay behavior exactly as agreed. Keep ranking/AI/network calls outside transaction; bound lock waits with safe retryable errors.
- [ ] Run `./mvnw verify -Dtest=BookingRaceIT,IdempotencyIT,BookingPriceIT -Dsurefire.failIfNoSpecifiedTests=false`. Pass: all allocation/replay assertions hold on independent DB connections; do not use one enclosing test transaction or H2.

## BE-07 Mock payment expiry and completion jobs

**Priority/dependencies:** P0; BE-06. Covers FR-8, BR-10/14/15, EC-08/10, V03/V04/V15.

**Files:** Create `payment/{PaymentService,PaymentCallbackController}.java`, `booking/{HoldExpiryJob,BookingCompletionJob}.java`, tests `payment/PaymentLifecycleIT.java`, `booking/BookingJobsIT.java`.

**Interfaces:** `applyCallback(actorId,paymentId,outcome,key)` follows accepted callback schema. `expireDue(now)` and `completeDue(now)` are idempotent scheduled operations with injected Clock.

- [ ] Write callback success/failure tests, opposite duplicate outcomes, unauthorized payment access, repeated callback with changed key, same-key mismatch, after-cancel/after-expiry callbacks and exact TTL equality.
- [ ] Write concurrent expiry/callback and repeated-job tests; assert one legal transition and audit event. Completion requires CONFIRMED and slot end passed, enabling review without page visit.
- [ ] Implement payment and booking updates in one transaction using the same lock coordinator; never revive terminal bookings. Batch workers discover IDs then acquire locks in global order and re-read eligibility; avoid holding an early booking-row lock before customer/resource locks.
- [ ] Run `./mvnw verify -Dtest=PaymentLifecycleIT,BookingJobsIT -Dsurefire.failIfNoSpecifiedTests=false`. Pass: five successful holds from BE-06 can be confirmed once, expired holds free capacity even with delayed sweeper, no card fields accepted.

## BE-08 Cancellation provider exceptions and atomic replacement

**Priority/dependencies:** P0; BE-01 policy decisions, BE-04, BE-06/07. Covers FR-4.4/4.5, FR-10, EC-02/05, V02/V08/V09.

**Files:** Create `booking/{CancellationService,CancellationPolicy,FlexiblePolicy,StrictPolicy,BookingReplacementService}.java`, tests `booking/{CancellationIT,ReplacementIT,ProviderClosureIT}.java`.

**Interfaces:** `cancel(actorId,bookingId,request)` returns refund amount and reason; approved cancellation preview and replace endpoint consume BE-01 version/acknowledgment contracts.

- [ ] Test FLEXIBLE 2-hour and STRICT 24-hour boundaries, agreed late percentage/rounding, unpaid cancellation, owner/provider access, duplicate cancellation/refund, stale preview and cancellation after start/end.
- [ ] Implement policy snapshot/version handling and one REFUND row per accepted paid cancellation. Provider-caused cancellation uses agreed refund policy and queues customer notification intent. Capacity is released with the state change.
- [ ] Implement accepted reduced-capacity/closure handling and stable customer discovery/retry in lock order. Test closure concurrent with booking and callback; assert no stale active booking survives closure.
- [ ] If atomic replacement accepted, lock old/new resources and slots in sorted order, validate new allocation, apply old cancellation and new booking in one transaction. A failed replacement retains the original; update key hashing and payment/refund semantics per BE-01. If deferred, change baseline and remove UI promise before shipping.
- [ ] Run `./mvnw verify -Dtest=CancellationIT,ReplacementIT,ProviderClosureIT -Dsurefire.failIfNoSpecifiedTests=false`. Pass includes opposite replacements, rollback and cancellation-versus-create races.

## BE-09 Notifications history and reviews

**Priority/dependencies:** P1; BE-07/08. Covers FR-7/9, BR-08/15/16, V05/V12.

**Files:** Create `notification/{OutboxWorker,NotificationService,NotificationController}.java`, `review/{ReviewService,ReviewController}.java`, booking history query; tests `notification/NotificationRecoveryIT.java`, `review/ReviewIT.java`.

**Interfaces:** Outbox records reference booking_events; deduplicate on event/recipient/type. GET notifications/read-state and booking history expose only authorized caller data.

- [ ] Write crash-gap/restart and duplicate-delivery tests: persist event/intent, restart worker, verify one notification and retryable logged-email delivery. Delivery failure cannot undo committed booking.
- [ ] Implement durable worker, bounded retries and operator-visible failed delivery state. Produce confirmation/cancellation/expiry/provider-cancellation notifications; never create confirmation notice on hold creation.
- [ ] Write review tests for own COMPLETED only, duplicate concurrent review, 1–5 bounds, aggregate count/rating; implement endpoint and DB uniqueness. Enforce booking history owner/provider access and meaningful actor/reason for every state change.
- [ ] Run `./mvnw verify -Dtest=NotificationRecoveryIT,ReviewIT -Dsurefire.failIfNoSpecifiedTests=false`. Pass: recovery and constraints proven on PostgreSQL.

## BE-10 Deterministic alternatives and ranking

**Priority/dependencies:** P1; BE-05/06. Covers FR-5 and V10. Java owns production ranking; AI lane assists evaluation only.

**Files:** Create `recommendation/{RecommendationStrategy,WeightedScoreStrategy,AlternativeService}.java`, `docs/evaluation/ranking-scenarios.json`, tests `recommendation/RankingTest.java`, `search/AlternativesIT.java`.

**Interfaces:** `rank(candidates,context): List<RankedAlternative>`; returns five normalized components and deterministic explanation plus explicitly relaxed constraints, matching BE-01.

- [ ] Freeze 20 labelled scenarios before weight tuning. Tests cover equal-price denominator, missing preferences, zero radius/budget, sparse reviews, stable ties and exclusion of customer-overlap/full/blocked slots.
- [ ] Implement approved bounded alternate horizon and filter relaxation, score weights 0.30/0.25/0.20/0.15/0.10; use total price and neutral rating 0.5 below three reviews. Define remaining normalization formulas in BE-01 decision note before coding.
- [ ] Rank feasible candidates before final best-match paging/top-K; attach alternatives to UNAVAILABLE/CONFLICT outside the rolled-back booking transaction. No model-generated explanation.
- [ ] Run `./mvnw verify -Dtest=RankingTest,AlternativesIT -Dsurefire.failIfNoSpecifiedTests=false`; record mean top-3 relevance against ≥4.0/5 target and five seeded scenarios each with ≥3 alternatives. Report misses honestly.

## BE-11 Bounded AI adapter

**Priority/dependencies:** P1; BE-01, BE-05, AI-01–AI-03. Covers FR-6, V11.

**Files:** Create `search/{IntentParserClient,ParseController,ParseValidator}.java`, tests `search/ParserAdapterIT.java`.

**Interfaces:** Public POST /search/parse → internal FastAPI /parse → BE-01 ParseResult. Java supplies referenceInstant/timezone/catalog and revalidates result before any search query.

- [ ] Test unknown category, malformed/extra fields, impossible date, decimal/negative money, party size 0/21, timeout, 429, service unavailable and client clock injection. Assert parser path never creates a booking or executes arbitrary SQL/tools.
- [ ] Implement strict deserialization, catalog validation and safe errors; three-second total deadline including any retry. No slow calls inside booking transactions. Add bounded rate limits and trusted internal authentication.
- [ ] Run `./mvnw verify -Dtest=ParserAdapterIT -Dsurefire.failIfNoSpecifiedTests=false`; then stop AI container and run normal search/booking smoke. Pass: manual flows still complete and timeout meets deadline tolerance recorded by test.

## BE-12 System evidence and delivery readiness

**Priority/dependencies:** P0 release gate; all backend tasks, FE-09 and AI-05. Covers PRD 11/12/16 and V15–V17.

**Files:** Create `tests/load/booking-race.js`, `tests/load/performance.js`, `scripts/demo.sh`, `docs/evaluation/results.md`, `docs/runbooks/startup.md`; extend CI and README.

- [ ] Run full `cd backend-java && ./mvnw verify`; run contract checks and cross-lane suites in CI. Every mutating endpoint gets an explicit non-owner/role negative test, including mock callback and nested resources.
- [ ] Run 50 one-seat requests with distinct customers against five seats, three fresh runs; assert five holds then five confirmations after callbacks. Separately run 200 concurrent attempts three times and assert zero overbooking. Record graceful rejection counts, lock waits and rollback evidence.
- [ ] Seed 200 services, approximately 1,500 slots/week and 50,000 bookings; record hardware/load parameters and p95 search/availability <500 ms, booking commit <800 ms. Separate service processing from external parser latency. Document measured misses and query plans.
- [ ] Rehearse fresh Compose startup with migrations, all demo beats, expired hold via controlled test Clock, key replay, provider closure and AI stopped. Test clock controls must be disabled in production/demo public API.
- [ ] Collect all PRD metrics with FE-09/AI-05: ≥95% confirmation on valid free-capacity attempts; relevance ≥4/5 on 20 scenarios; parser ≥26/30; alternatives accepted by ≥50% of 10 users; median completion ≤3 minutes for 5 users. Record sample/method and misses.
- [ ] Update traceability for BR-01–BR-16, EC-01–EC-10 and FR groups; retain reproducible evidence and recorded demo. Obtain separate explicit approval before any commit, push or deployment.

**Developer review:** Explain why per-slot locks cannot protect BR-02, demonstrate lock-order participation for provider/job paths, and identify the durable record that recovers a lost notification. Review answers before accepting the release gate.
