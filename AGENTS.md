# AGENTS.md

## Mandatory rules
- Read `ASTRA_MASTER_PROMPT.md` (if present), `SHAADI_SEATING_SOLVER_BUILD_SPEC.md`, `PROJECT_PROGRESS.md`, and relevant docs before each task.
- Local-first only. Never create/deploy AWS resources or require cloud credentials.
- Do not execute deployment commands.
- Hard constraints are enforced by deterministic domain logic and independently validated.
- Never mark an invalid or partial plan as valid.
- Never leak organizer-only relationship/conflict notes to guest-facing views.
- Never fake data, API behavior, test results, or completed features.
- Implement small vertical slices; run tests after meaningful changes.
- Update progress and implementation log after each meaningful session.
- `DEPLOYMENT.md` is future instructions only and must be based on the final codebase.

<API_TASKS>
Before responding to any non-trivial API engineering task — designing, implementing, mocking, testing, monitoring, documenting, or deploying an API or Postman Flow — read `postman/skills/api-builder/SKILL.md` and follow it. It is the default entry point for API work in this repository. Pure questions and trivial one-line edits do not need it.
</API_TASKS>
