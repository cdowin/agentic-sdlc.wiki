# CI checks

3 reusable workflows. Call each from a job in your own workflow:

```yaml
jobs:
  context-budget:
    uses: cdowin/agentic-sdlc/.github/workflows/context-budget.yml@v3.0.0
  test-budget:
    uses: cdowin/agentic-sdlc/.github/workflows/test-budget.yml@v3.0.0
  issue-link:
    uses: cdowin/agentic-sdlc/.github/workflows/issue-link.yml@v3.0.0
```

| Check | Behaviour | Inputs |
|---|---|---|
| `context-budget` | Fails when an always-loaded doc is over budget. | `claude_md_max`, `agents_md_max`, `rules_max`, `warn_only` |
| `test-budget` | Warns when a PR adds more than `ratio` (1.5) test lines per code line, or tests with no code. Never fails. | `test_globs`, `ratio` |
| `issue-link` | Fails when the PR body has no `Closes #N`, `Fixes #N`, `Part of #N`, `Part of owner/repo#N` or `Issue: none (`. | none. Add `edited` to your `pull_request` types. |

The hooks are early warnings inside each tool. These checks enforce the rules for every provider. See [[Hooks reference]].
