# Research: Add Usage Section to README

## Decision 1: Scope of change

- **Decision**: Modify only `README.md` to add a `## Usage` section.
- **Rationale**: The issue states "The README has only a title. Add a short section \"Usage\"..." and the runner rules prohibit changing `.github` and agent configuration. CI also only checks that README exists and is non-empty.
- **Alternatives considered**:
  - Add usage details in a separate doc: rejected (not requested; adds unnecessary files/scope).
  - Modify CI to validate the Usage section: rejected (issue does not request it; `.github` changes are disallowed by runner rules).

## Decision 2: Section content/wording

- **Decision**: Use one clear sentence: `This repository is used for tests.`
- **Rationale**: The issue requires "one sentence that explains that this repository is used for tests." This wording is minimal, unambiguous, and satisfies the requirement exactly.
- **Alternatives considered**:
  - Longer explanatory sentence with extra context: rejected (risks exceeding "one sentence" intent and adds assumptions).
  - Multiple sentences/examples: rejected (violates the stated requirement).

## Decision 3: Placement and formatting

- **Decision**: Place `## Usage` after the existing description line, separated by a blank line, using standard Markdown.
- **Rationale**: Matches common README structure and preserves existing content. Keeps the README simple and readable.
- **Alternatives considered**:
  - Put Usage before description: rejected (less natural; would reorder existing content unnecessarily).
  - Use different heading level: rejected (`##` is consistent and clear).

## Decision 4: Verification approach

- **Decision**: Verify by inspecting `README.md` content and running the same check as CI (`test -s README.md`).
- **Rationale**: Directly confirms acceptance criteria and existing CI constraint.
- **Alternatives considered**:
  - Add automated markdown lint/test tooling: rejected (out of scope; no tooling in repo).

## Open Questions (for summary)

- None blocking. The exact sentence wording is unspecified but the chosen sentence meets the issue's requirement.
