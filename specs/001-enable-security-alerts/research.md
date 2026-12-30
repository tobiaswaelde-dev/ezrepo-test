# Research: What can this repository scan?

| Decision | Evidence and rationale | Alternative considered |
|---|---|---|
| Verify the live default branch first. | Local `main` at `8c73777` contains two Markdown files and `.github/workflows/ci.yml`. The issue checkout also contains `package.json`, `package-lock.json`, and Spec Kit's `markdown_sections.py`. No remote is configured. | Inferring live language support from this checkout could select files missing on GitHub. |
| Check GitHub Actions support in CodeQL default setup. | The existing workflow uses `actions/checkout@v4`. Workflow definitions can be analysis targets. GitHub must confirm eligibility and a completed analysis. | An advanced workflow would require separate scope. npm manifests alone do not establish JavaScript source coverage. |
| Use repository settings for Dependabot alerts. | Dependency discovery and vulnerability alerts can operate without scheduled version updates. A lack of vulnerable dependencies is valid. | A Dependabot version update schedule would introduce unrelated pull requests. |
| Verify the actual provider connection. | Public visibility alone cannot establish access to security data. | A personal administrator session could mask missing provider permissions. |

These are local observations and planning decisions. GitHub settings, provider grants, and job history were unavailable.
