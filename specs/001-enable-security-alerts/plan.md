# Implementation Plan: Security alert access for ezRepo

**Branch:** `ezrepo/issue-6-2b799e6f` · **Date:** 2026-12-30 · **Input:** [Issue #6 specification](spec.md)

## Summary

Use existing GitHub security settings and the connected ezRepo provider. Verify each alert list under the actual provider identity, then inspect a fresh synchronization job. This plan authorizes no live changes.

## Technical Context

- **Target:** `tobiaswaelde-dev/ezrepo-test` only. GitHub administration and ezRepo operator access are external prerequisites.
- **Local evidence:** The existing issue worktree at `.` includes extra files absent from local `main`. See [research](research.md). Confirm the live default branch before selecting a scanner.
- **Validation:** Manual settings review, three authenticated reads and one new job. Existing CI only checks `test -s README.md`. No runtime, storage, release, or performance changes are required.

## Constitution Check

The local constitution contains template placeholders. Before and after design, the applicable constraints are planning only, no agent or workflow edits, no credential handling, and no GitHub operations in this run. The design satisfies these constraints.

## Project Structure

`specs/001-enable-security-alerts/` contains the specification, `checklists/requirements.md`, this plan, [research](research.md), [evidence model](data-model.md), [read checks](contracts/alert-reads.md), [validation guide](quickstart.md), and [tasks](tasks.md). No source files are planned.

## Phase 0: Confirm eligibility and ownership

The administrator records the baseline: visibility, default branch and revision, organization policies, dependency graph, security settings, existing analyses, and Actions availability. The provider owner identifies the connection used for this repository. Escalate locked settings to the policy owner without changing organization-wide defaults.

## Phase 1: Configure and verify

1. In repository security settings, verify the dependency graph and enable it if required for Dependabot alerts. Confirm or enable Dependabot alerts and secret scanning separately. Recheck effective settings.
2. Keep any working code scanning setup. Otherwise inspect CodeQL default setup for GitHub Actions or another detected supported language. If eligible, enable default setup and verify a successful analysis of the default branch. If detection fails, setup remains dormant, or analysis fails, document the reason and request an administrator decision on a separately scoped scanner. Do not add dummy code or claim coverage.
3. Check effective provider access using the [read checks](contracts/alert-reads.md). Have the authorized owner resolve only missing grants. Recheck all three after any change.
4. Follow the [validation guide](quickstart.md). Both success criteria must pass. If reads work but the job warns, investigate the selected connection and run diagnostics before considering any ezRepo changes.

## Recovery

Record prior settings and grants before changes. If an adjustment causes problems, pause and involve the owner. Revert only an approved, newly introduced change after assessing its impact on protection and shared connections. Preserve existing protections and findings. Repeat verification after recovery.
