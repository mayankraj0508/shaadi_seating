# SHAADI SEATING SOLVER — IMPLEMENTATION-READY BUILD SPECIFICATION

Version: 1.0  
Purpose: Source of truth for local-first implementation by Astra.  
Hackathon context: WeMakeDevs × AWS Winter Hacks 2026, December 17–20, 2026.  
Current scope: Complete application implementation and verification locally. AWS deployment is deferred.

---

## 1. Product definition

Shaadi Seating Solver is a relationship-aware wedding seating decision platform for large Indian weddings. It is not merely a drag-and-drop seating chart. It helps organizers manage guests, families, relationships, restrictions, preferences, seating capacity, last-minute changes, and explainable seating decisions.

Core promise:

> 400 guests. Dozens of relationships. Hundreds of constraints. One intelligent seating plan.

Primary demonstration scale:
- Approximately 400 guests.
- Approximately 40 tables.
- 10 seats per table.
- Multiple families and social groups.
- Elderly guests, children, VIPs, and guests with accessibility needs.
- Dozens of hard restrictions and soft preferences.

The product must remain manageable within the hackathon timeline. Prefer one cohesive application and a modular architecture over microservices.

## 2. User roles and privacy

At minimum, design for:
- Wedding organizer/admin: full access to guest records, relationships, restrictions, seating, versions, reports, and crisis tools.
- Guest-facing lookup user: access only to their own seating assignment and non-sensitive directions/details.

If full authentication is too costly for the local demo, implement a clearly labelled local demo mode and keep authorization boundaries in the service/API design. Do not pretend demo mode is production authentication.

Sensitive conflict descriptions and organizer notes are private. Public/guest-facing views may show only the assigned table, seat, and safe venue directions. They must never reveal why two people were separated or any private family note.

## 3. Main modules and expected behavior

### 3.1 Wedding Command Center
Show real values derived from persisted data:
- Total guests.
- Confirmed, pending, declined RSVP counts.
- Number of tables and total capacity.
- Occupied and available seats.
- Assigned and unassigned guests.
- Active hard and soft constraints.
- Unresolved conflicts/infeasibility warnings.
- Accessibility-related seating requirements.
- Current seating-plan status and last update.

All dashboard figures must update after relevant operations. Avoid static placeholder statistics once data exists.

### 3.2 Guest and RSVP management
Support:
- Create, view, edit, and archive guests.
- Name and optional contact information.
- Family/group membership.
- RSVP state: pending, confirmed, declined.
- Guest category (adult, child, elderly, VIP or equivalent extensible categories).
- Dietary notes/preferences where relevant.
- Accessibility needs.
- Preferred companions and restricted companions as structured relationships/constraints, not unstructured text alone.
- Search, filters, sorting, and pagination or performant list virtualization.
- Bulk import using a documented CSV format, with row-level validation and an error report.
- Seed/demo data for a 400-person event.

Declined guests must not be silently assigned. Pending guest treatment must be explicit and configurable.

### 3.3 Family and relationship intelligence
Represent relationships as explicit records with:
- Source guest.
- Target guest.
- Relationship type.
- Directionality or symmetric semantics.
- Strength/priority where appropriate.
- Visibility/privacy classification.
- Optional note.
- Created/updated metadata.

Support at least:
- Parent/child.
- Spouse/partner.
- Sibling.
- Grandparent/grandchild.
- Cousin.
- Uncle/aunt/niece/nephew.
- Friend.
- Positive affinity.
- Conflict/avoid.
- Custom relationship.

Provide a useful visual relationship explorer/graph. Graph visualization must reflect stored relationships and support selecting a guest to inspect linked people. Avoid making the graph a decorative-only image.

### 3.4 Constraint management

Separate hard constraints from soft preferences.

Hard constraints are mandatory:
- Two guests must not share a table.
- Two guests must sit together where the rule is explicitly mandatory.
- Table capacity cannot be exceeded.
- Each eligible guest may be assigned at most once.
- A guest must not be assigned to an unavailable/closed table.
- Accessibility requirements must be respected when represented as mandatory.
- Restricted zones/table requirements must be respected.
- Locked assignments must remain unchanged unless explicitly unlocked.
- Any additional organizer-defined mandatory restriction.

Soft constraints are preferences:
- Family members near one another.
- Friends/cousins together.
- Couples together.
- Elderly guests near food counter or convenient access.
- Children near parents/guardians.
- VIP proximity to stage or preferred zone.
- Dietary/group compatibility where the organizer requests it.
- Minimize distance or movement from an existing plan.

Each constraint needs:
- Type.
- Hard/soft classification.
- Priority/weight.
- Affected guest IDs and/or table/zone IDs.
- Parameters.
- Active/inactive state.
- Human-readable explanation.
- Creation source (manual, imported, assistant-proposed).
- Audit timestamps.

Detect contradictory hard constraints before or during optimization. Do not silently downgrade a hard constraint to soft. If infeasible, explain the conflict set as clearly as practical.

### 3.5 Seating optimizer

This is the core engineering differentiator.

Design and implement a deterministic, testable optimization pipeline. The existing project concept calls for a hybrid heuristic approach, including simulated annealing and repair/ejection handling. Keep the final implementation practical for the hackathon and explain the selected algorithm in `docs/SOLVER_SPEC.md`.

Minimum pipeline:
1. Normalize guests, tables, seats, constraints, and any existing plan.
2. Filter guests based on RSVP/eligibility rules.
3. Validate input and detect obvious contradictions.
4. Construct an initial feasible assignment where possible.
5. Improve soft-constraint score without violating hard constraints.
6. Use a repair/ejection mechanism for difficult placements when appropriate.
7. Run an independent validator over the final result.
8. Return a structured result: valid/infeasible/partial, assignments, unassigned guests, score breakdown, satisfied/unsatisfied soft preferences, violations, warnings, algorithm metadata, and runtime.

Algorithm requirements:
- Hard constraints are enforced by construction where possible and always checked independently afterward.
- Soft preferences use explicit, documented weights.
- Do not use one opaque “AI score”.
- Avoid unstable random results. Use a fixed/recorded seed for reproducibility in tests and demo.
- If randomized optimization is used, make seed and time/iteration budget explicit.
- Never claim global optimality unless proven.
- Clearly distinguish feasible solution from best-known heuristic solution.
- If there is no feasible solution, return infeasible and actionable diagnostics. Never return an invalid plan as valid.
- Handle partial assignment explicitly when full assignment is impossible.
- Include timeouts and cancellation-safe behavior if supported by the runtime.

Suggested objective dimensions:
- Maximize satisfied weighted soft preferences.
- Minimize conflict risk (hard conflicts remain prohibited).
- Minimize family/group fragmentation.
- Minimize distance from preferred zones.
- Minimize guest movement from the previous plan.
- Avoid unnecessary changes to locked assignments.

The independent validator must verify at least:
- Every assigned guest exists and is eligible.
- No duplicate guest assignment.
- Table and seat capacity.
- No unavailable table assignments.
- All hard separation rules.
- All hard together rules.
- Locked assignments.
- Accessibility/location hard rules.
- Unknown IDs and malformed assignments.
- Unassigned guest accounting.

### 3.6 Interactive floor plan
Provide an interactive venue layout with:
- Tables and table labels.
- Seat occupancy/availability.
- Stage.
- Food counters.
- Entrance and exit.
- Washrooms.
- Main pathways.
- Accessibility zones/paths where relevant.

Support:
- Select a table and inspect assigned guests.
- Show occupancy and remaining capacity.
- Highlight selected guest and their table.
- Search guest and locate their table.
- Distinguish unavailable/locked/full tables visually.
- Use a clear legend.

A simple top-down 2D venue layout is acceptable; it must be interactive and based on actual seating data.

### 3.7 Manual seating editor
Support:
- Assign guest to a seat/table.
- Move guest between seats/tables.
- Swap guests.
- Move a family/group when feasible.
- Lock/unlock assignments.
- Undo/redo if practical.
- Immediate validation feedback.

A manual action that violates a hard constraint must be rejected or require the user to resolve the violation; it must never silently persist an invalid “valid” plan. Explain the specific rule that blocks the action.

### 3.8 Wedding Crisis Engine
Simulate and handle:
- Guest cancellation.
- Unexpected arrival.
- Newly reported conflict.
- Table becomes unavailable.
- Guest accessibility requirement changes.
- Family/group change.
- Locked assignment conflict.

Crisis workflow:
1. Capture the event/change.
2. Snapshot the current valid plan.
3. Recompute only what is necessary where possible.
4. Preserve unaffected/locked assignments.
5. Minimize the number of guests moved and movement distance.
6. Validate the new plan independently.
7. Present a before/after comparison.
8. Explain moved guests and reasons.
9. Allow accept/reject and preserve the previous version.

Never overwrite the previous valid plan before the replacement is validated and accepted.

### 3.9 Explainability
For each assignment or plan, explain using actual structured evidence:
- Which hard rules were satisfied.
- Which soft preferences contributed to the score.
- Which preferences could not be satisfied.
- Why a guest was placed at a particular table.
- Why a manual move was blocked.
- Why a scenario is infeasible.
- What changed between versions.

Do not invent family relationships or claim that a preference was satisfied unless the data and scoring record support it.

### 3.10 What-if simulation
Support practical scenarios such as:
- 10 additional guests arrive.
- Table 15 becomes unavailable.
- Two guests must now be separated.
- A family group must sit together.
- An elderly guest needs a table near the food counter.

Simulation must operate on a copy/snapshot and show impact without changing the active plan until accepted.

### 3.11 Guest seating finder
Allow lookup by a safe identifier or controlled search. Return only:
- Guest name as appropriate.
- Table number/name.
- Seat number if available.
- Safe directions/venue landmarks.

Do not expose conflict rules, private notes, relationship graph, or organizer-only information.

### 3.12 Reports and exports
Support useful reports:
- Table-wise guest list.
- Family-wise guest list.
- Unassigned guest list.
- Accessibility seating list.
- Constraint summary.
- Seating plan print view.
- CSV export.
- PDF export if feasible with the chosen local stack.

Exports must be generated from actual persisted data and respect privacy scope.

### 3.13 Version history
Support:
- Save named seating-plan versions.
- Timestamp and reason.
- Compare two versions.
- Show guest movements.
- Restore a previous version as a new active version (do not destroy history).
- Link crisis events to the resulting version where practical.

### 3.14 Conversational assistant
Provide a conversational interface for requests such as:
- “Uncle Rajesh and Uncle Suresh should never sit together.”
- “Keep all grandparents close to the food counter.”
- “Show all unassigned guests.”
- “Generate a new seating arrangement with minimum guest movement.”
- “Why did you place these guests together?”

Safety/correctness:
- Parse a request into a proposed structured action.
- Show the interpretation and affected entities.
- Ask for confirmation before changing important constraints or active seating.
- Use deterministic application services for actual reads/writes/optimization.
- Do not let an LLM invent relationships, silently add rules, or override hard constraints.
- If no AI provider/API key is configured, core application functionality must still work. Provide a local deterministic command/intent fallback or clearly labelled assistant-disabled mode.
- Keep secrets out of source control and browser bundles.

---

## 4. Main end-to-end user journey

The app must support this complete local demo:

1. Start the application using documented local commands.
2. Load a clearly labelled sample wedding with about 400 guests and 40 tables.
3. Open the command center and inspect actual totals.
4. Search for a guest and inspect their family/relationship context.
5. Add or inspect hard and soft constraints.
6. Generate a seating plan.
7. View optimizer status, score breakdown, unassigned guests, and validation result.
8. Open the interactive floor plan and inspect tables.
9. Attempt a prohibited manual move and see the exact blocking rule.
10. Trigger a crisis (for example, a table becomes unavailable or a late conflict is reported).
11. Compare old and new plans, including number of guests moved.
12. Accept the new plan and inspect version history.
13. Search a guest in the privacy-safe seating finder.
14. Export a table-wise report.

The three-minute recorded demo should prioritize the strongest working path, not attempt to show every screen.

## 5. Data and persistence

The implementation must persist:
- Weddings/events.
- Guests.
- Families/groups.
- Relationships.
- Tables and venue zones.
- Constraints/preferences.
- Seating plans and assignments.
- Plan versions.
- Crisis/change events.
- Audit events where appropriate.

A local database is required. The app must start and run without AWS. The implementation agent must choose a practical database and document the decision. Favor a reliable, low-friction local setup over a cloud-dependent design. If using a database requiring Docker, provide a clear alternative or one-command local startup and verify it.

Create a data access boundary/repository layer where it materially helps future portability, but do not overabstract. Future AWS integration is deferred; do not implement a cloud adapter now.

Seed data must be deterministic and repeatable. Include sample conflict relationships and accessibility needs, but clearly mark all data as synthetic.

## 6. API and service boundaries

Define and implement documented API contracts for:
- Wedding dashboard and event management.
- Guest CRUD/search/import.
- Family/group CRUD.
- Relationship CRUD/graph query.
- Constraint CRUD/validation.
- Table/venue layout.
- Generate seating plan.
- Validate plan.
- Manual assignment/move/swap.
- Crisis simulation and acceptance.
- What-if simulation.
- Explainability query.
- Guest seating lookup.
- Reports/exports.
- Version history/restore.
- Assistant intent proposal/confirmation.

Use consistent request/response envelopes, validation errors, status codes, and stable IDs. Keep optimizer logic in a dedicated domain/service module rather than embedding it in HTTP route handlers.

## 7. Security, privacy, and reliability

Even for a hackathon:
- Validate all input on the server.
- Do not trust frontend validation alone.
- Keep organizer-only fields out of public responses.
- Avoid exposing secrets.
- Use safe local demo credentials if authentication is implemented; document them as demo-only.
- Add basic rate limiting or request safeguards where appropriate.
- Handle database errors and invalid IDs cleanly.
- Use transactions or safe update semantics for plan acceptance/version changes.
- Preserve the last valid plan if a new optimization fails.
- Provide loading, empty, error, and success states.
- Log useful diagnostics without leaking sensitive notes.

## 8. Local-first technology decision

The coding agent should inspect existing files first. If the repository is empty, select a coherent, maintainable stack that:
- Runs on a normal developer laptop.
- Has clear local setup steps.
- Supports interactive React UI.
- Supports a typed backend/API.
- Supports local persistence.
- Has a test runner.
- Does not require AWS or a paid AI provider.
- Avoids unnecessary infrastructure.

Document the exact selected versions, package manager, database, and commands in README and `docs/DECISIONS.md`. Do not spend time debating multiple stacks; make one practical decision and proceed.

## 9. Performance and acceptance targets

Use the 400-guest / 40-table seed scenario as the main performance test. Set a practical target for generating a feasible plan on a normal laptop and record actual measured time. Do not fabricate performance numbers.

The app should remain responsive while optimization runs. If needed, run optimization in a worker/background task or show progress, but avoid introducing complex infrastructure.

## 10. Test matrix

At minimum test:

### Constraint correctness
- Mandatory separation.
- Mandatory together.
- Contradictory mandatory together/separation.
- Table capacity.
- Guest assigned exactly once.
- Unavailable table.
- Locked assignment.
- Accessibility rule.
- Invalid guest/table IDs.

### Optimizer behavior
- Feasible ordinary scenario.
- 400 guests / 40 tables.
- Insufficient capacity.
- Infeasible hard constraints.
- Partial assignment behavior.
- Reproducible result with fixed seed.
- Soft preference score breakdown.
- No hard-constraint violations in any result marked valid.

### Crisis behavior
- Cancellation.
- Late arrival.
- Table unavailable.
- New conflict.
- Preserve unaffected assignments where possible.
- Minimum movement calculation.
- Failed crisis plan leaves old valid plan intact.

### Privacy
- Guest lookup cannot reveal organizer-only notes.
- Guest-facing exports omit private conflict information.

### End-to-end
- Seed → guest search → constraints → optimize → floor plan → invalid move blocked → crisis simulation → accept → version compare → export.

Record test commands and outcomes in `PROJECT_PROGRESS.md` and `IMPLEMENTATION_LOG.md`.

## 11. Scope priority

### Essential MVP — must work
- Local app startup and persistence.
- Wedding dashboard.
- Guest CRUD/search and seeded dataset.
- Tables and capacity.
- Relationship/constraint management.
- Deterministic optimizer with hard constraints.
- Independent validator.
- Floor plan.
- Manual assignment with validation.
- Crisis simulation with disruption reporting.
- Guest lookup with privacy.
- Core tests and reproducible demo.

### Hackathon differentiators — implement after MVP
- Relationship graph visualization.
- Explainability panel and score breakdown.
- What-if simulation.
- Version history and compare.
- CSV/PDF reports.
- Conversational assistant using safe structured actions.

### Optional polish — only after core stability
- Advanced graph interactions.
- More elaborate animation.
- Additional report formats.
- Advanced analytics.

Do not sacrifice MVP correctness to complete optional polish.

## 12. Future AWS deployment boundary

AWS deployment is explicitly outside the current implementation phase. The eventual guide should propose the smallest credible AWS footprint after inspecting the actual code and checking current AWS pricing/Free Tier eligibility.

Do not assume every AWS service marked “available on both plans” is free of charge. Do not use EC2, Aurora, RDS, Glue, Step Functions, Security Hub, or other services unless the final architecture truly needs them. Keep the future design minimal and cost-conscious. No AWS resource is to be created as part of the current work.
