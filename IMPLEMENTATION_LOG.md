# Implementation log

## 2026-12-12

- Read all ten supplied files. The local folder had no application or Git metadata. The linked repository returned no refs during the approved read-only check.
- Initialized local package and API project. Postman initialized with remote workspace creation skipped. Built the Node/SQLite store and deterministic demo roster with a 400-person fixture.
- Added guest, family, venue, relationship and constraint workflows, a standalone validator, bounded optimizer and worker, manual editor, versioned crisis previews, public token lookup, reports and deterministic assistant.
- Added local domain, HTTP persistence and browser checks. Early tests found a late-arrival disruption regression. Ordering remaining placements by prior-seat presence fixed it. `npm test` then passed the four original solver checks and the SQLite initialization check. The controlled test seated 400 guests in 250.1 ms during that run.
- Created the React organizer shell, public finder, interactive venue map, forms, and print report. Initial `npm run build`, `npm run lint` and `npm run typecheck` passed after correcting a missing assistant import and an unused service import.
- Added live HTTP coverage for records, private lookup, saved versions, draft completion and SQLite reopen. Added feasible-closure and bounded failure fixtures. The latest `npm test` passed 9 tests with zero failures. The 400-person all-eligible run completed in 207.3 ms on this machine during that test run.
- Fixed a browser failure where a static module request with an unexpected Origin was rejected. Origin checks now protect mutations and lookups, while public static assets retain their same-origin security headers. Replaced the Windows test-server subprocess with an isolated Playwright startup and teardown. Fixed guest-link sharing so the organizer can open the link even if clipboard permissions deny copying.
- `npm run lint`, `npm run typecheck` and `npm run build` exited 0. `npm run test:e2e` passed 2 checks in 13.3 seconds on installed Edge. Verified the organizer flow through swap, undo, rejected edit, crisis preview and acceptance, version comparison, CSV download, assistant confirmation and guest-link opening. The print check confirmed the guest lookup code was hidden.
- Verified an isolated `npm ci --offline --no-audit` install, build and disk-backed boot. Started the final workspace with `npm start` on port 4173 and verified the initial roster and desktop layout. The clean-install check used the populated npm cache.
- Postman OpenAPI lint passed locally, and the reusable Local Smoke collection passed all five requests and assertions against a disposable instance. Remote Postman governance could not be fetched. Registered the spec and both collections locally with no cloud workspace.
- Updated root setup, progress and implementation notes plus the architecture, API, database, solver, testing, demo and limitation docs. Wrote the root AWS runbook from the local implementation and official pricing and service documentation. AWS hosting, credentials and provisioning were outside this work.

### Initial Git release

- Rechecked the requested GitHub remote. It advertised no refs. Initialized local Git on `main`.
- Repeated `npm test` (9 passed, including the 400-person scale check in 104.1 ms), `npm run lint`, `npm run typecheck`, `npm run build`, and `npm run test:e2e` (2 passed in 9.1 seconds). All exited 0.
- Checked tracked paths against the intended source, tests, and docs. Local guest data, build output and browser artifacts are ignored. No common GitHub or AWS credential patterns or private-key markers appeared in the project-file scan.
