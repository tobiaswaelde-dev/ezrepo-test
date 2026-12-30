# Quickstart / Verification: Add Usage Section to README

This feature is documentation-only. No build or runtime dependencies are required.

## Implementation target (when executed later)

Edit `README.md` so it becomes:

```markdown
# ezrepo-test
Test repository for the ezRepo test environment

## Usage
This repository is used for tests.
```

(Exact spacing may vary slightly, but the `## Usage` heading and the single sentence must be present.)

## Verification steps

1. Confirm the Usage section exists:
   - `rg -n "^## Usage$" README.md`
2. Confirm the sentence exists:
   - `rg -n "This repository is used for tests\." README.md`
3. Confirm the README is non-empty (CI check):
   - `test -s README.md && echo OK`
4. Confirm no restricted files changed:
   - `git status --short` should show only intended files (e.g., `README.md`, `specs/001-readme-usage/*`, `.ezrepo/result.md` as the summary file).

## Acceptance checklist

- [ ] `README.md` has a `## Usage` heading
- [ ] `Usage` section contains one sentence explaining the repo is used for tests
- [ ] Existing title/description preserved
- [ ] No `.github/` or agent config changes
