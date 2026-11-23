# agentic-sdlc

A small, provider-neutral kit for teams that work with coding agents. It does 3 jobs:

1. It says which agent and which model to use for which work: [AGENTS-AND-MODELS.md](https://github.com/cdowin/agentic-sdlc/blob/main/AGENTS-AND-MODELS.md).
2. It ships hooks and CI checks that keep agents safe and repos lean.
3. It runs the SDLC as Claude Code workflows: split and review-batch now; wave and plan in 4.1.

It tracks no work and reads no config file. Hooks read env vars; workflows read inputs.

**Guides** (`guides/`)
- [[Adopting]]
- [[Install for Claude Code]]
- [[Install for Codex]]
- [[FAQ]]
- [[Migrating from 2.x to 3.0]]
- [[Migrating-to-v5]]
- [[Releasing]] (maintainers)

**Reference** (`reference/`)
- [[Hooks reference]]
- [[CI checks]]
- [[Workflow split]]
- [[Workflow review-batch]]
- [[Agent chief-of-staff]]
- [[Tools per role]]

Source and releases: https://github.com/cdowin/agentic-sdlc
