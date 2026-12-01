# SmartBook Frontend Implementation Plan

> **For agentic workers:** Use superpowers:subagent-driven-development or superpowers:executing-plans when implementation is authorized. Checkboxes track future work; no commit or deployment is authorized by this plan.

**Goal:** Let customers discover, hold, pay for and manage bookings, and let providers manage schedules with clear, truthful status and recovery paths.

**Architecture:** React consumes Java APIs as the authority for availability, prices and status. Typed contracts and fixture-backed mocks allow independent UI delivery; real PostgreSQL-backed E2E gates are required before release. FastAPI is reached through Java, never directly from the browser.

**Tech Stack:** Proposed React with TypeScript and Vite, TanStack Query, React Router, Vitest, Testing Library, MSW and Playwright. React/Next.js remains open in TRD; BE-01 must record the selected frontend platform and pin compatible versions before setup. Vite avoids unnecessary SSR work for this student app.

**Spec:** [Validation report](../../research/2026-12-01-github-validation.md), root PRD v2 and TRD v2. [Backend plan](2026-12-01-backend-tasks.md) defines shared task dependencies.

## Global constraints

- Display venue-local times in Asia/Ho_Chi_Minh from UTC instants; show date/timezone explicitly around booking review and midnight.
- Show integer VND totals and PER_PERSON/PER_BOOKING units. Party size 1–20; server computes prices.
- A create response is PENDING_PAYMENT, never CONFIRMED until successful mock payment. Ten-minute countdown is advisory.
- AI filters are visible/editable before search; booking always needs explicit customer confirmation. No card inputs or model API keys in browser.
- Roles are sets; UI hiding is convenience and server ownership enforcement is required.
- Proposed contract changes in V06/V08/V09 require BE-01 approval. Screens that depend on them can be prototyped against fixtures but cannot claim working integration.

## Review focus

1. Connection drops after server committed a booking: FE-04 must retry identical body with same key.
2. Two tabs or stale results show capacity that was consumed: FE-03/05 handle server rejection and refetch.
3. Client clock differs from server or page reloads during hold: FE-04 refetches authoritative state.
4. User switches account or token expires: FE-02 clears account-scoped cache and prevents stale mutations.
5. AI response is slow, malicious or stale relative to latest input: FE-06 retains manual filters and ignores superseded responses.

## Paths and verification conventions

All files below are proposed new files under `frontend/`; existing remote folders contain placeholders. Shared interfaces come from `contracts/openapi.yaml` and `contracts/ai-search.schema.json`, owned in BE-01. Generate API types into `src/lib/api-types.ts`; do not hand-maintain duplicate DTOs.

FE-01 establishes `npm run typecheck`, `npm run test -- --run`, `npm run build` and `npm run test:e2e`. Later tasks run focused test paths with the test command and all touched type checks. Expected result is zero failures; these are future verification commands, not already passing checks.

## FE-01 Typed app shell and contract fixtures

**Priority/dependencies:** P0; BE-01 fixtures; mock work can precede running backend.

**Files:** `package.json`, lockfile, `src/main.tsx`, `src/App.tsx`, `src/lib/{api-client,api-types,query-client}.ts`, `src/test/{setup,handlers}.ts`, `src/lib/api-client.test.ts`.

**Interfaces:** API client returns BE-01 DTOs and branches on `error.code`; query keys include account identity and search criteria. Safe GET retries are distinct from booking/payment mutations.

- [ ] Write client tests for 400/401/403/409/422/429, timeout and unexpected error body; raw server stack/HTML must not leak into UI.
- [ ] Bootstrap approved frontend stack, routes and shared loading/empty/error states. Generate types and MSW handlers from validated fixtures.
- [ ] Define `useSearch(criteria)`, `useBooking(id)` and mutation wrappers with explicit pending state; no automatic booking mutation retry with a fresh key.
- [ ] Run `npm run typecheck`, focused api-client tests and `npm run build`. Add scripts to CI; pass means shell renders and contract fixture drift fails CI.

## FE-02 Accounts role navigation and preferences

**Priority/dependencies:** P0; FE-01; integration BE-03. Covers FR-1, V12/V15.

**Files:** `src/features/auth/{LoginPage,RegisterPage,ResetPasswordPage,PreferencesPage}.tsx`, `src/features/auth/session.ts`, `src/features/auth/session.test.tsx`.

**Consumes/produces:** BE-01 auth/me/preferences/logout/reset; authenticated navigation and intent restoration. Session strategy follows approved backend token/cookie contract.

- [ ] Test customer/provider multi-role account, expired session, forbidden page, logout/account switch and reset expiry/replay response. Assert old account's bookings/notifications are removed from cache.
- [ ] Implement registration/login/reset/logout and preferences with valid categories, integer budget, time windows and travel distance. Provider role must come from server provisioning, never a trusted dropdown claim.
- [ ] Preserve safe intended navigation after login, but require a fresh review before booking mutation. Do not replay stale form submissions automatically after authentication.
- [ ] Run focused session tests and typecheck; integrate against real BE-03 and verify unauthorized actions fail server-side even if UI is bypassed.

## FE-03 Discovery service detail and slot calendar

**Priority/dependencies:** P0; FE-01; integration BE-04/05. Covers FR-3, V07/V10/V14.

**Files:** `src/features/search/{SearchPage,SearchFilters,ServiceDetailPage,SlotCalendar}.tsx`, `src/lib/{money,time}.ts`, corresponding `*.test.tsx`/`*.test.ts` files.

**Interfaces:** URL-backed SearchCriteria → GET /services; detail/slots → selected slot + party size, reviewed later in FE-04.

- [ ] Test midnight UTC/local display, PER_PERSON multiplication versus PER_BOOKING, missing coordinates, empty results, paging and party size exceeding availability. Match agreed seat/shared-resource copy from BE-01.
- [ ] Implement filters for keyword/category/date/time/total budget/party/rating/distance and sort. Present loading/empty/error states; retain filters on navigation. Never filter by unit price when user entered total budget.
- [ ] Render slot IDs with remaining seats as a snapshot; cancel/ignore superseded searches and include criteria in cache keys. Use venue-local date selection and explicit timezone labels.
- [ ] Run focused search/time/money tests and typecheck. Against real BE-05, assert filters return fixture IDs and two tabs can recover when last seats disappear.

## FE-04 Review hold mock payment and resilient retries

**Priority/dependencies:** P0; FE-02/03; integration BE-06/07; BE-01 accepted quote contract. Covers FR-4/8, EC-07–EC-10, V03/V04/V06/V14.

**Files:** `src/features/booking/{BookingReviewPage,BookingStatusPage,MockPaymentPanel,HoldCountdown}.tsx`, `src/features/booking/booking-intent.ts`, `src/features/booking/booking-flow.test.tsx`.

**Interfaces:** Review shows authoritative quote; POST /bookings with stable Idempotency-Key and immutable accepted request → BookingResponse. Payment uses paymentId and its own retry-safe callback intent.

- [ ] Test double-click, refresh, network loss after commit and retry: same account/body reuses stored key; changed slot/party/accepted quote creates a new intent only after explicit review. Never persist access tokens in the booking-intent payload.
- [ ] Implement review with total, unit, party size, slot date/time, policy and explicit create confirmation. On accepted PRICE_CHANGED contract, show new total and require reconfirmation; no silent resubmit.
- [ ] Render PENDING_PAYMENT with server-derived expiry, refresh status on reload/reconnect and poll within agreed rate bounds. At zero countdown, fetch status; client cannot declare paid/expired as authoritative. Mock success/failure buttons must be labelled and collect no card data.
- [ ] On success/failure/cancel/expiry invalidate booking, availability, search and notification queries. Display CONFIRMED only from server response; replayed hold response may be old, so fetch current booking status.
- [ ] Run focused booking-flow tests; add Playwright `e2e/booking-retry.spec.ts` with real BE-06/07 and lost-response interception. Pass: one booking/payment/confirmation, truthful status and safe recovery.

## FE-05 Cancellation conflicts alternatives and replacement

**Priority/dependencies:** P1; FE-04; integration BE-08/10. Covers FR-4.4/4.5, FR-5/10, V08–V10.

**Files:** `src/features/booking/{MyBookingsPage,CancellationDialog,AlternativeList,ReplacementDialog}.tsx`, `src/features/booking/management.test.tsx`, `e2e/conflicts.spec.ts`.

**Consumes:** Paged own bookings/history; cancellation preview/acknowledgment; 409 alternatives with components/explanation/relaxedConstraints; atomic replacement only if BE-01 approves endpoint.

- [ ] Test UNAVAILABLE with remaining seats, CONFLICT from personal overlap, no feasible alternatives and 409 refresh without losing filters. Display reason from code plus safe details; show which constraints an alternative relaxes.
- [ ] Implement policy preview and explicit acknowledgment of refund consequence. Show different accepted FLEXIBLE/STRICT outcomes; duplicate submit cannot cause duplicate refund.
- [ ] Implement approved atomic replacement as one backend operation. Failure retains original booking; never simulate it with sequential browser cancel/create. If baseline formally defers replacement, remove the entry point and document gap.
- [ ] Render booking state history and available actions according to server state; refetch stale preview/status conflicts. Selecting alternative requires review and a new explicit create intent.
- [ ] Run focused management tests and real `e2e/conflicts.spec.ts`; pass: rejected last-seat request offers feasible alternatives and booking an alternative succeeds without changing original intent's idempotency payload.

## FE-06 Natural language search with editable filters

**Priority/dependencies:** P1; FE-03; integration BE-11, AI-01–AI-04. Covers FR-6 and V11.

**Files:** `src/features/search/{NaturalLanguageSearch,ParsedCriteriaReview}.tsx`, `src/features/search/natural-language.test.tsx`, `e2e/ai-fallback.spec.ts`.

**Interfaces:** Public Java POST /search/parse accepts text/locale per BE-01; returns ParseResult. Show exact parsed date/time/party/total budget/location before applying criteria; it never calls POST /bookings.

- [ ] Test missing/ambiguous fields, parse failure, timeout, 429, malicious text, unsupported category and old response after newer input. Manual controls stay enabled during and after failure.
- [ ] Implement editable review, necessary follow-up prompts and cancel/retry. Avoid sending browser clock as trusted reference; display venue timezone and interpreted date explicitly.
- [ ] Apply parsed criteria only on user action; no inferred confirmation, invented slots or model-written availability/price copy. Handle parser errors with manual filters.
- [ ] Run focused parser UI tests and `e2e/ai-fallback.spec.ts` with AI stopped. Pass: customer still searches, creates hold and confirms through mock payment.

## FE-07 Provider catalog schedules and exception workflow

**Priority/dependencies:** P1; FE-02/03; integration BE-04/08. Covers FR-2, FR-10.4, V02/V09/V12/V13.

**Files:** `src/features/provider/{ProviderDashboard,ServiceForm,ResourceForm,RulesEditor,ExceptionForm,ProviderBookingsPage}.tsx`, `src/features/provider/provider.test.tsx`, `e2e/provider.spec.ts`.

**Interfaces:** Provider-owned venues/services/resources/rules/exceptions/bookings. Approved exception impact preview and confirmation contract, if selected in BE-01.

- [ ] Test price units, capacity bounds, midnight-wrapping rules, partial closures/reduced capacity and forbidden resources. Explain impact on active bookings/refunds before applying destructive schedule changes.
- [ ] Implement provider creation/editing including venue and approved image workflow, weekly rules and exceptions. Present backend regeneration result; preserve booking history in UI. Handle stale version/ownership rejections.
- [ ] Implement provider booking list and approved cancellation workflow. Refresh calendar/bookings after mutation and display persisted customer notification through FE-08.
- [ ] Run focused provider tests and real E2E: provider creates service/resource/rule, customer books, provider closes slot, customer sees resulting cancellation and notification. Pass requires actual backend transitions, not mocked UI alone.

## FE-08 Notifications reviews and rating display

**Priority/dependencies:** P1; FE-04/05/07; integration BE-09. Covers FR-7/9, BR-08/15.

**Files:** `src/features/notifications/{NotificationList,NotificationBadge}.tsx`, `src/features/reviews/{ReviewForm,ReviewsList}.tsx`, feature tests.

**Interfaces:** Caller-scoped notification/read-state endpoints; completed-booking review create; paged service reviews and aggregates.

- [ ] Test empty/unread lists, account switch, duplicate notification IDs, review on non-COMPLETED booking and duplicate review rejection. Validate 1–5 selection and safe comment rendering.
- [ ] Implement list/read state and navigation to authorized booking. Deduplicate worker retries by server ID; no promise that email was delivered simply because booking succeeded.
- [ ] Render review action only when server says eligible; handle race/duplicate refusal. Refresh aggregate rating/count after accepted review.
- [ ] Run focused feature tests; verify real completed-booking and notification delivery/retry fixtures through BE-09 integration.

## FE-09 End to end evidence accessibility and demo

**Priority/dependencies:** P0 release gate; FE-01–FE-08, BE-12, AI-05. Covers all FR groups and PRD metrics.

**Files:** `e2e/{customer,authorization,provider,ai-fallback}.spec.ts`, `playwright.config.ts`, `docs/demo-script.md`, `docs/evaluation/usability.md`; extend CI and README.

- [ ] Run typecheck, all component tests, production build and Playwright against fresh seeded Compose. Verify search → review → hold → pay → confirmed → cancel, conflict → alternative, provider exception → notification, review eligibility and AI outage.
- [ ] Test keyboard focus/labels/error announcements, narrow/mobile viewport, midnight date labels, slow network and session expiry during review. Directly attempt forbidden requests; hiding buttons is insufficient evidence.
- [ ] Run 10-user alternative acceptance study (target ≥50%) and 5-user task-time study (median ≤3 minutes); record protocol, anonymized observations, failures and actual numbers. Participants may overlap, but keep both sample requirements explicit.
- [ ] Rehearse all PRD section 16 demo beats with BE-12, including recorded concurrency backup and system with AI stopped. Capture reproducible commands and evidence; obtain separate approval for deployment.

**Developer review:** Explain how a retry keeps the original request identity, why countdown zero is not a server state transition, and how the interface avoids silently accepting a changed price.
