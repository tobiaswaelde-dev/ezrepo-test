# Validation guide for authorized operators

1. Confirm the repository and connection in ezRepo. Have the administrator verify all three effective settings and the latest successful default-branch analysis. Stop if scanning is pending or blocked.
2. Use approved provider diagnostics to perform the [three reads](contracts/alert-reads.md). If diagnostics cannot run under the actual connection, escalate to its owner. Never copy a token into an issue or substitute an administrator's session.
3. Record only the [sanitized results](data-model.md). Three successful lists pass SC-001 with the settings verified. An empty list passes; a denied read blocks acceptance. Do not create test secrets or vulnerabilities.
4. Start a repository synchronization in ezRepo. Open the new job by ID and wait for its terminal status. Verify `Succeeded` and no `Unavailable alert types` warning. Inspect the security pages for availability; empty pages alone prove nothing.
5. Record the job reference and outcome. Any other status or remaining warning fails SC-002. Check the job's provider selection and sanitized diagnostics, correct the cause within approved scope, and repeat the checks with a new run.
