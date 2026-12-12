# IMPLEMENTATION ROADMAP — LOCAL FIRST

All phases below are local development phases. AWS deployment is not a development phase in this roadmap.

## Phase 0 — Repository and environment inspection
- Inspect repository, runtime, package manager, available tooling.
- Record assumptions and chosen stack in `docs/DECISIONS.md`.
- Create the root documentation and initial progress tracker.
- Acceptance: setup plan is concrete; no cloud credentials/resources required.

## Phase 1 — Foundation and local persistence
- Create frontend/backend structure and shared types.
- Configure local database, migrations/schema, seed scripts.
- Add health endpoint and application shell.
- Add lint, type-check, test, and build scripts.
- Acceptance: fresh local setup starts successfully; seed data loads.

## Phase 2 — Wedding dashboard and guest workflows
- Implement wedding/event overview.
- Implement guest CRUD, search, filters, RSVP states.
- Implement family/group management and CSV import validation.
- Acceptance: dashboard numbers derive from persisted records.

## Phase 3 — Relationships and constraints
- Implement relationship records and graph query.
- Implement hard/soft constraints, priorities, validation and contradiction detection.
- Add relationship graph UI.
- Acceptance: all constraints are persisted and server-validated.

## Phase 4 — Optimizer and independent validator
- Implement input normalization, feasibility checks, initial assignment, optimization, repair, scoring, and validator.
- Add reproducible seeded 400-guest scenario.
- Acceptance: valid plans have zero hard violations; infeasible cases are explicit.

## Phase 5 — Floor plan and manual editor
- Implement interactive 2D floor plan and seat inspection.
- Implement assignment, move, swap, locks, undo/redo where feasible.
- Acceptance: invalid moves are blocked with an explanation.

## Phase 6 — Crisis and what-if workflows
- Implement cancellation, arrival, unavailable table, new conflict, and changed accessibility scenario.
- Compare before/after and quantify disruption.
- Acceptance: failed recomputation does not replace the active valid plan.

## Phase 7 — Explainability, guest lookup, reports, versions
- Implement assignment explanations from actual scoring data.
- Implement privacy-safe guest lookup.
- Implement version history/compare/restore.
- Implement CSV and PDF if feasible.
- Acceptance: private organizer notes never appear in guest-facing output.

## Phase 8 — Conversational assistant
- Implement structured intent proposals and confirmation.
- Use deterministic domain services for actions.
- Ensure app works without external AI credentials.
- Acceptance: assistant cannot bypass hard validation.

## Phase 9 — Integration, reliability, UI polish
- Run unit/integration/frontend/E2E tests.
- Fix critical defects.
- Verify responsive layouts and all error/empty/loading states.
- Measure 400-guest optimizer runtime.
- Acceptance: main end-to-end workflow passes locally.

## Phase 10 — Final local demo and documentation
- Verify fresh setup instructions.
- Prepare synthetic demo data and three-minute script.
- Update README, progress, implementation log, known limitations.
- Create `DEPLOYMENT.md` based on actual implementation.
- Acceptance: local app is reproducible; deployment guide exists; no deployment was performed.
