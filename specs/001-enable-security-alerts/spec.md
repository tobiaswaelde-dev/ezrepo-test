# Feature Specification: Security alert access for ezRepo

**Issue:** [#6](https://github.com/tobiaswaelde-dev/ezrepo-test/issues/6) · **Created:** 2026-12-30 · **Status:** Draft

## User Scenarios & Testing

### User Story 1 - Read all three alert types (Priority: P1)

As an ezRepo operator, I need to distinguish a repository with no findings from one whose alerts are unavailable. This is the prerequisite for testing security pages.

**Independent test:** With the connected provider account, check each alert list for `tobiaswaelde-dev/ezrepo-test` separately.

1. **Given** all three features are enabled and accessible, **when** the provider reads Dependabot, code scanning, and secret scanning alerts, **then** each returns a list, possibly empty.
2. **Given** one type is inaccessible, **when** the other two reads succeed, **then** record the missing type as a blocker and leave acceptance pending.

### User Story 2 - Verify synchronization (Priority: P1)

As a tester, I need a successful repository job so I can test the security pages without an availability warning.

**Independent test:** On a repository with verified alert access, run a fresh sync and inspect that run.

1. **Given** the previous job reported `Unavailable alert types`, **when** the new job finishes, **then** its status is `Succeeded` and that warning is absent.
2. **Given** all reads succeeded, **when** the job still reports `Warning`, **then** retain the run reference for investigation and leave the issue open.

### Edge Cases

- An existing configuration may already work. Verify it before making changes.
- If no supported scan target exists, record the limitation. An empty list alone cannot demonstrate active scanning.
- A successful administrator read cannot establish the connected account's access.

## Requirements

### Functional Requirements

- **FR-001:** A repository administrator must confirm or enable Dependabot alerts and secret scanning for the target repository.
- **FR-002:** The administrator must check the default branch for eligible content and confirm active code scanning or document a blocker.
- **FR-003:** The ezRepo provider account must be able to read each of the three alert lists through the GitHub API using the least access required.
- **FR-004:** An operator must synchronize this repository after verification and check the new job's final status and warnings.
- **FR-005:** Verification records must exclude credentials, secrets, and alert contents.

### Key Entities

The repository has three alert types. Each read is specific to the connected provider account. A synchronization job belongs to one repository and has its own status and warnings.

## Success Criteria

### Measurable Outcomes

- **SC-001:** All three features are enabled and the connected account successfully reads 3 of 3 alert lists. Zero findings is valid.
- **SC-002:** One fresh repository job ends in `Succeeded` with zero occurrences of `Unavailable alert types`.

## Assumptions

The issue reports public visibility and an earlier warning. Live state requires confirmation. Authorized administrators and an ezRepo operator will perform the work. Creating findings, changing application behavior, updating dependencies, and adding workflow files are outside scope.
