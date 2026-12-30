# Tasks: Document pull request checks (#3)

## Setup and prerequisites

No installation is required. Confirm that `.github/workflows/ci.yml` still declares an unfiltered `pull_request` trigger.

## User Story 1: Know when CI runs (P1)

- [ ] T001 [US1] Append `## Checks` after the introduction in `README.md` with exactly one sentence explaining that the CI workflow runs for every pull request. Preserve the existing text and run the [validation guide](quickstart.md).

**Independent test:** Confirm the heading appears once and a reader can tell that even documentation-only pull requests trigger CI (FR-001 and FR-002).

## Dependencies and delivery

T001 covers the full issue. It has no task dependencies or parallel work. Review the diff for unrelated edits and commit the validated README change separately with references to T001 and #3.
