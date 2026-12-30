# Research: When CI runs

**Decision:** Document pull request coverage in one sentence.

**Evidence:** `.github/workflows/ci.yml` declares `pull_request` without branch or path filters. The `main` branch restriction belongs to the separate `push` trigger.

**Alternatives considered:** Listing push triggers or explaining local execution would expand the one-sentence scope in the issue description.
