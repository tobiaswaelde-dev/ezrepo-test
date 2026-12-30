# Implementation Plan: Document pull request checks

**Issue:** #3 · **Branch:** `ezrepo/issue-3-b391e819` · **Date:** 2026-12-30 · [Specification](spec.md)

## Summary

Append `## Checks` after the README introduction. Separate the heading from surrounding text with blank lines. Use one sentence stating that the CI workflow runs for every pull request. Preserve the existing text.

## Technical Context

The root README uses Markdown with a single top-level title. The CI job checks only that `README.md` exists and is nonempty. Review the wording and heading manually because the job cannot detect incorrect claims or duplicate sections.

## Constitution Check

The supplied constitution is an unfilled template. Before and after design review, the plan meets the issue constraints: one documentation change, no dependencies, and no workflow edits.

## Project Structure

### Documentation

The [research](research.md) records the trigger evidence. The [data model](data-model.md) confirms there is no state to change. The [validation guide](quickstart.md) covers the [task](tasks.md).

### Repository root

Only `README.md` needs an implementation edit. Use `.github/workflows/ci.yml` as a read-only reference. No interface contracts change.

## Delivery and validation

Complete the edit and validation in one task. If the workflow gains filters before implementation, flag the discrepancy for review before publishing the claim. Otherwise, verify the diff and commit the README change separately for #3.
