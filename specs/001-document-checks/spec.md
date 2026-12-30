# Feature Specification: Document pull request checks

**Issue:** #3 · **Branch:** `ezrepo/issue-3-b391e819` · **Created:** 2026-12-30

## User Scenarios & Testing

### User Story 1 - Know when CI runs (Priority: P1)

As a contributor preparing a pull request, I want to know whether CI will run automatically so I can tell if I need to start it myself.

**Independent test:** Read the README alone and identify which pull requests trigger CI.

**Acceptance scenario:** Given a contributor reading the project introduction, when they reach “Checks,” then one sentence tells them the CI workflow runs for every pull request.

### Edge Cases

The wording must cover documentation-only pull requests and must not imply that pull requests are the only CI trigger.

## Requirements

### Functional Requirements

- **FR-001:** The README must contain one section titled “Checks” and preserve the existing title and introduction.
- **FR-002:** The section must contain exactly one sentence explaining that the CI workflow runs for every pull request.

## Success Criteria

### Measurable Outcomes

- **SC-001:** A reviewer finds exactly one “Checks” heading and one sentence beneath it.
- **SC-002:** From that sentence alone, a contributor can answer “yes” to “Will CI run for my documentation-only pull request?”

## Assumptions

The issue description defines the scope. Local commands and changes to CI behavior are outside it.
