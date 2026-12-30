# Tasks: Add Usage Section to README

**Input**: Design documents from `/specs/001-readme-usage/`
**Prerequisites**: plan.md (required), spec.md (required), research.md, quickstart.md

**Tests**: No automated tests requested. Verification uses the existing CI check and manual/content checks from quickstart.

**Organization**: Tasks are grouped by user story. This feature has a single user story (P1).

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1)
- All tasks include exact file paths

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Confirm context and target files

- [ ] T001 Review issue requirements and constraints in `specs/001-readme-usage/spec.md`
- [ ] T002 [P] Confirm current README content and CI expectation in `README.md` and `.github/workflows/ci.yml` (read-only)

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: No foundational infrastructure needed for this documentation-only change

- [ ] T003 Confirm no constitution/restricted-area constraints apply beyond runner rules (read-only check of repository root)

**Checkpoint**: Ready to implement user story

---

## Phase 3: User Story 1 - Understand repository purpose from README (Priority: P1) 🎯 MVP

**Goal**: Add a clear Usage section to the README so visitors know the repository is used for tests.

**Independent Test**: Open `README.md` and verify it contains `## Usage` and one sentence stating the repository is used for tests; run `test -s README.md`.

### Implementation for User Story 1

- [ ] T004 [US1] Edit `README.md` to add a `## Usage` section after the existing description
- [ ] T005 [US1] Add the single sentence `This repository is used for tests.` under `## Usage` in `README.md`
- [ ] T006 [US1] Verify existing README title/description remain unchanged in `README.md`

**Checkpoint**: User Story 1 is complete and independently verifiable

---

## Phase 4: Polish & Cross-Cutting Concerns

**Purpose**: Final verification and handoff artifacts

- [ ] T007 [P] Run content verification commands from `specs/001-readme-usage/quickstart.md` against `README.md`
- [ ] T008 [P] Confirm git status shows only intended changes (no `.github/` or agent config files)
- [ ] T009 Write planning/implementation summary to `.ezrepo/result.md`

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - start immediately
- **Foundational (Phase 2)**: Depends on Setup - minimal for this feature
- **User Story 1 (Phase 3)**: Depends on Foundational phase
- **Polish (Phase 4)**: Depends on User Story 1 completion

### User Story Dependencies

- **User Story 1 (P1)**: No dependencies on other stories (only story)

### Within User Story 1

- T004 before T005/T006 verification of final state
- T005 completes the requested content
- T006 confirms no unintended content changes

### Parallel Opportunities

- T001 and T002 can run in parallel (read-only)
- T007 and T008 can run in parallel after implementation
- No parallel implementation tasks for `README.md` because they touch the same file

---

## Parallel Example: User Story 1

```bash
# Not applicable: single-file documentation change (README.md)
# Run sequentially:
# T004 -> T005 -> T006
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational confirmation
3. Complete Phase 3: User Story 1
4. **STOP and VALIDATE**: Check README content and `test -s README.md`
5. Complete Polish tasks and write `.ezrepo/result.md`

### Notes

- This plan intentionally does NOT implement the README change now because the user requested planning artifacts only.
- If implementation is later requested, follow tasks T004-T006 only, then verify.
