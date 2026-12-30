# Tasks: Security alert access for ezRepo

These are future operator tasks for `tobiaswaelde-dev/ezrepo-test`. Paths are relative to this directory and identify guidance. No repository edits are required.

## Phase 1: Setup

- [ ] T001 Confirm the authorized repository administrator, provider owner, and ezRepo operator for the connection described in `plan.md`.

## Phase 2: Prerequisites

- [ ] T002 Have the administrator compare the live default branch with `research.md`, check policy and Actions eligibility, and capture the repository baseline from `data-model.md`.

## Phase 3: US1 — Read all alert lists (P1)

**Independent test:** Verify active features and three successful provider reads using `contracts/alert-reads.md` (SC-001).

- [ ] T003 [US1] Verify the dependency graph and confirm or enable Dependabot alerts per `plan.md`. Reopen settings to confirm effective state.
- [ ] T004 [US1] Confirm or enable secret scanning per `plan.md` and verify the resulting state.
- [ ] T005 [US1] Check current analyses and supported languages per `research.md`. Preserve working scanning or configure eligible CodeQL default setup. Verify a successful analysis or record the blocker per `plan.md`.
- [ ] T006 [P] [US1] Have the provider owner verify repository selection and read grants per `contracts/alert-reads.md`, resolving any gaps with the minimum approved permissions.
- [ ] T007 [US1] After T003–T006 pass, verify all three reads per `contracts/alert-reads.md`. Record each Alert read type, HTTP status, and list outcome per `data-model.md`. Resolve failed checks before proceeding.

## Phase 4: US2 — Verify the repository job (P1)

**Independent test:** On a verified connection, inspect one fresh job for `Succeeded` and no `Unavailable alert types` warning (SC-002).

- [ ] T008 [US2] Start a new ezRepo sync per `quickstart.md` and capture the Sync job reference and time per `data-model.md`.
- [ ] T009 [US2] Verify that run's terminal status, warning state, and security pages per `quickstart.md`. Record the Sync outcome per `data-model.md` and investigate any failure.

## Phase 5: Evidence review

- [ ] T010 Check both criteria in `spec.md` against the sanitized records in `data-model.md`. Report missing evidence or blocked checks without exposing sensitive data.

## Dependencies and implementation strategy

Complete T001 and T002 in order. For US1, T006 can run alongside the administrator's T003–T005. T007 is the first independently useful milestone. US2 requires T007; T009 depends on the exact run from T008, so keep those tasks sequential. Complete T010 last. Both stories are required for issue acceptance.
