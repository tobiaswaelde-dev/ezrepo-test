# Existing GitHub alert list checks

For an authorized operator using the ezRepo connection, the GitHub REST base path is `/repos/tobiaswaelde-dev/ezrepo-test`. Append each suffix independently.

| Method | Suffix | Fine-grained repository permission |
|---|---|---|
| GET | `/dependabot/alerts` | Dependabot alerts: Read |
| GET | `/code-scanning/alerts` | Code scanning alerts: Read |
| GET | `/secret-scanning/alerts` | Secret scanning alerts: Read |

Verify repository inclusion and effective account access. For other authentication types, have the owner confirm equivalent access under the provider's rules. Keep administrator privileges separate from the provider. Use approved diagnostics that suppress response bodies, especially secret scanning results.

Each check requires HTTP `200` and a JSON array, including `[]`. For `401`, check connection validity. For `403` or `404`, check rate limits, repository selection, feature availability, policy, and grants before drawing conclusions. Respect retry guidance for transient or rate-limited responses. Any unresolved failure leaves SC-001 open.
