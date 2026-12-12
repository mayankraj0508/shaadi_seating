# Real-World Demo Rehearsal Report

Assessment date: 2026-12-12
Scope: local application only. No AWS resources, deployment, paid services, real personal information, or production-code changes were used.

## Executive Result

The real-world 400-guest rehearsal passed through the actual application UI and HTTP API.

- Browser rehearsal: 1 passed, 0 failed
- Final plan: valid
- Final assigned guests: 390
- Final unassigned guests: 0
- Independent validator: accepted the final plan
- Locked assignments: 2 retained
- Closed table: Table 40, with 0 assignments
- Persistence after restart: verified
- Focused UI consistency audit: passed
- Application bugs found: none

## Environment

- Node.js: `v24.21.0`
- npm: `11.19.0`
- Operating system: Microsoft Windows 11 Home Single Language, 64-bit
- Application server: local loopback on port 4198
- Database: disposable SQLite file under the session-state directory
- Project root: `C:\Users\Admin\Downloads\Shaadi-Seating-Solver-Handoff\shaadi-seating-solver`

## Reusable Synthetic Dataset

Dataset file:

- `C:\Users\Admin\Downloads\Shaadi-Seating-Solver-Handoff\shaadi-seating-solver\DEMO_REHEARSAL_DATASET.json`

Dataset contents:

- 400 synthetic guests
- 40 synthetic families/groups
- 40 tables
- 10 seats per table
- 121 relationship records
- 106 seating rules
- 392 confirmed guests
- 5 pending guests
- 3 declined guests
- 5 guests requiring accessible seating
- 5 VIP guests
- 80 child guests
- 20 hard together rules
- 1 hard separation rule
- 85 zone preferences

The dataset uses synthetic Indian names and contains no real personal information.

## Workflow Evidence

### 1. Dataset creation and population

The application was started with an empty disposable database and the reusable dataset was populated through the real `/api/records/*` HTTP endpoints.

Observed after population:

- Revision: 707
- Guests: 400
- Tables: 40
- Groups: 40
- Relationships: 121
- Rules: 106
- Confirmed: 392
- Pending: 5
- Declined: 3
- Accessible: 5

### 2. Venue and tables

The application state contained 40 tables, each with a capacity of 10 seats.

The final floor plan rendered all 40 tables and showed Table 40 as closed.

### 3. Relationships and constraints

The populated state contained 121 relationships and 106 rules.

The browser rehearsal verified:

- Hard together rules kept affected guests at the same table.
- The hard separation rule kept affected guests at different tables.
- Accessible guests were assigned only to accessible tables.
- The final plan had no duplicate guest assignments.
- The final plan had no duplicate table-seat assignments.
- Table occupancy never exceeded capacity.

### 4. Initial seating generation

The organizer UI generated a seating plan from the 400-guest dataset.

Observed:

- Plan status: valid
- Assigned: 392
- Unassigned: 0
- Independent validator status: valid

### 5. Manual seating edit, undo, and redo

The browser rehearsal:

1. Selected Rajesh Sharma.
2. Swapped him with a seated table mate.
3. Applied the edit.
4. Confirmed Undo became enabled.
5. Clicked Undo.
6. Confirmed Redo became enabled.
7. Clicked Redo.

The edit, undo, and redo workflow completed successfully.

### 6. Locked seating assignments

The browser rehearsal locked:

- Rajesh Sharma
- Nisha Sharma

Observed:

- Two locks were persisted.
- The independent validator accepted the locked plan.
- Both locked assignments remained unchanged through cancellations, arrival, and table closure.

### 7. Last-minute cancellations

The What-if UI was used to cancel:

- Suresh Sharma
- Rohan Sharma
- Ishaan Sharma

Each cancellation preview was accepted.

Observed after the three cancellations and the later arrival:

- Confirmed guests: 390
- Pending guests: 5
- Declined guests: 5

### 8. New guest arrival

The What-if UI used the last synthetic guest in the dataset, `Diya Das (Pune)`, as the unexpected arrival.

Observed:

- The guest began as declined.
- The arrival preview was valid.
- The arrival was accepted.
- The final plan remained complete after the later cancellation.

### 9. Table closure and crisis reseating

The What-if UI closed Table 40.

Observed:

- Preview status: valid
- Preview assigned: 390
- Preview unassigned: 0
- Scenario accepted
- Table 40 became unavailable
- Final plan contained no assignment at Table 40
- Final plan remained valid

### 10. Independent validation

The independent `/api/validate` endpoint was called before and after the full rehearsal.

Observed:

- Initial plan: valid
- Final plan: valid

The browser-side assertions also checked duplicate guests, duplicate seats, capacity, accessibility, hard together/separation rules, and lock retention.

### 11. Guest lookup

The organizer UI searched for Rajesh Sharma, opened the private guest link, and found his seat.

Observed:

- The private guest finder displayed the heading `Rajesh Sharma`.
- The lookup workflow completed successfully.

### 12. Reports

The organizer UI downloaded `shaadi-tables.csv`.

Observed:

- Suggested filename: `shaadi-tables.csv`
- CSV rows: 391 including the header
- Final assignment rows: 390
- No organizer-only conflict note
- No confidential relationship note

### 13. Floor-plan visual verification

The actual floor plan was inspected through Playwright at:

- Desktop viewport: 1440 x 1000
- Mobile viewport: 390 x 844

Verified:

- 40 table elements rendered
- Table labels were readable
- Table 40 was visibly closed
- The selected table showed 10 visible seat numbers
- The desktop layout did not overflow the page
- The mobile page did not overflow horizontally
- The floor plan used internal horizontal scrolling on mobile

Screenshots:

- Desktop: `C:\Users\Admin\Downloads\Shaadi-Seating-Solver-Handoff\shaadi-seating-solver\DEMO_REHEARSAL_FLOOR_DESKTOP.png`
- Mobile: `C:\Users\Admin\Downloads\Shaadi-Seating-Solver-Handoff\shaadi-seating-solver\DEMO_REHEARSAL_FLOOR_MOBILE.png`

### 14. Restart and persistence

The application was stopped and restarted with the same disposable database.

Observed after restart:

- Health: `ok`
- Revision: 718
- Guests: 400
- Tables: 40
- Assigned: 390
- Unassigned: 0
- Plan status: valid
- Locks: 2
- Table 40 available: false
- Assignments on Table 40: 0
- Confirmed: 390
- Pending: 5
- Declined: 5

The final plan, locks, RSVP changes, and closed table persisted after restart.

## Focused UI Consistency Audit

The reported critical discrepancy was investigated separately with a fresh disposable database and a focused browser test.

### Persisted plan

The fresh database was populated through the real API, placed 390 confirmed guests, cancelled three guests, accepted one arrival, and closed Table 40.

Observed persisted state:

- Revision: 713
- Plan status: valid
- Assigned: 390
- Unassigned: 0
- Table 40 available: false
- Table 40 assignments: 0
- Tables 01-39 occupancy: 10/10 each
- Table 40 occupancy: 0/10

No assignment targeted Table 40.

### Occupancy source of truth

The floor-plan tile and selected-table panel use the same persisted current-plan assignment array:

- `src/ui/floor.tsx` - `Venue`: builds the tile occupancy map from `draft ?? state.current?.plan` assignments.
- `src/ui/floor.tsx` - `Floor`: derives `assignments` from `workingDraft ?? state.current?.plan`, then filters `tableSeats` for the selected table.
- `src/server/store.ts` - `state`: returns the persisted model and current version from SQLite.
- `src/server/store.ts` - `commit`: stores the accepted plan and model together in the SQLite transaction.

No closed-table occupancy cache or separate UI occupancy source was found.

### Browser audit

A focused Playwright audit ran against the restarted application and passed:

- 40 floor-plan table tiles rendered.
- Every tile's `aria-label` matched the persisted assignment count.
- Tables 01-39 showed 10/10 occupancy.
- Table 40 showed `0 of 10 occupied`.
- Table 40 was marked closed and was not marked full.
- Selecting Table 40 showed `0/10 occupied` and ten available seat rows.
- Reloading the page preserved the same Table 40 display.

The focused audit was 1 passed, 0 failed.

### Screenshot finding

The saved desktop and mobile rehearsal screenshots show Table 40 as `T40` with `Closed`; they do not contain a `10/10` occupancy marker for Table 40.

The critical claim that the screenshots display Table 40 as `10/10 occupied and Closed` was not reproducible. The actual persisted plan, tile accessibility label, tile text, selected-table panel, and restarted-page display all showed Table 40 as closed with zero assignments.

No UI or data fix was necessary.

## Test Counts

| Test Category | Passed | Failed | Skipped |
|---|---:|---:|---:|
| Real-world browser rehearsal | 1 | 0 | 0 |
| Focused UI consistency audit | 1 | 0 | 0 |
| Initial independent validation | 1 | 0 | 0 |
| Final independent validation | 1 | 0 | 0 |
| Persistence restart check | 1 | 0 | 0 |
| Existing E2E suite | 3 | 0 | 0 |

The Playwright rehearsal completed in approximately 14 seconds.

## Issues Found

### QA harness selection issue - corrected, not an application bug

- Description: The first rehearsal attempt selected `Diya Das (Jaipur)` by name, but that name also exists for a confirmed earlier guest. The intended arrival was the final declined guest, `Diya Das (Pune)`.
- Reproduction: Search by `Diya Das (Jaipur)` in the 400-guest synthetic dataset.
- Expected: The arrival scenario should use the final declined guest.
- Actual: The test selected a confirmed duplicate-name guest.
- Resolution: The rehearsal test was corrected to select the final dataset guest and assert its name and declined status.
- Application impact: None. No production code was changed.

### Confirmed application bugs

No reproducible application bug was found during the rehearsal.

### Critical discrepancy status

Not reproduced. The persisted plan and UI consistently reported Table 40 as closed with 0/10 occupancy after restart.

## Remaining Work

- Hosted HTTPS, reverse-proxy, and AWS behavior remain outside local scope.
- Linux deployment behavior remains unverified.
- Global solver optimality is not claimed; the demonstrated result is valid, not globally optimal.
- The final report is for a local, disposable rehearsal database.
- The prior statement that the screenshots showed Table 40 as 10/10 occupied and Closed was incorrect; the actual screenshots and focused audit showed Closed with 0/10 occupancy.

## Final Verdict

- Does the actual application run the complete local wedding workflow? Yes.
- Does the 400-guest dataset populate correctly? Yes.
- Does the seating solver produce a valid independent result? Yes.
- Does the final plan respect the tested constraints and locks? Yes.
- Does table closure reseating work? Yes.
- Does the application persist the final state after restart? Yes.
- Are all major requested local journeys verified? Yes.
- Are there critical or high-severity application issues? No.
