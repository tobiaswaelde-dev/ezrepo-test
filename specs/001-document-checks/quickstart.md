# Validate the README change

After editing, run these commands from the repository root with Git and a POSIX shell:

```sh
test -s README.md
git diff --check HEAD -- README.md
git diff HEAD -- README.md
```

The first two commands should exit successfully without output. The diff should preserve the title and introduction and add only one `## Checks` section. Read its single sentence and confirm that it covers every pull request, including documentation-only changes. Compare it with the `pull_request` trigger in `.github/workflows/ci.yml`.
