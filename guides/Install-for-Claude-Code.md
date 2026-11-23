# Install for Claude Code

```sh
claude plugin marketplace add cdowin/agentic-sdlc
claude plugin install agentic-sdlc@agentic-sdlc
```

You get:

- 6 agents with their model set: `developer`, `simplifier`, `test-writer`, `tech-writer` on Sonnet; `reviewer`, `architect` on Opus.
- The skill `agents-and-models`.
- 4 hooks. See [[Hooks reference]].

Set an env var in `.claude/settings.json` under `"env"`.

For Codex, see [[Install for Codex]]. For the CI checks, see [[CI checks]].

Pinned version in this page: `v=v4.0.0` (the plugin installs the current release; the pin applies to the CI example and Codex paste).
