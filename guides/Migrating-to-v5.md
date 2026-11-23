# Migrating from v4 to v5

v5 makes the tracker the only state. A ready issue goes in; a merged PR comes out. Re-running `flow` at any time is safe: it reads every task's state from GitHub through `bin/queue-state`.

## Removed, and what replaces it

| v4 | v5 |
|---|---|
| `wave`, `split`, `plan` (heavy) workflows | `flow` is the one loop; order comes from GitHub `blocked-by` links |
| `doc-sdlc` workflow | removed (v4.22.0); the lens skills stay as on-demand checklists |
| Codex execution adapter (`codex/adapter.js`) | a Codex session is a worker that follows the builder rules and the report protocol |
| agents `developer`, `worker`, `integrator`, `brief-writer`, `architect`, `simplifier`, `tech-writer`, `test-writer` | 4 roles: `chief-of-staff` (lead), `builder` (brief and spec are its modes), `lander`, `reviewer` (simplicity lens folded in) |
| wave branch, chains, converge, `converge_gate` | 1 draft PR per group, opened when work starts; each green report lands into it |
| local full-suite gate before the PR | CI is the gate: the fast lane on every push to the draft PR, the heavy lane once when it is marked ready |
| `bin/wave-land`, `--wave`, `WAVE_LAND_*` | `bin/land`, `--branch`, `LAND_*` |

## New

- `bin/queue-state`: the deterministic tracker read flow acts on (trusted authors only, validated branch names, the PR's Closes list, open holds findings).
- `bin/gate wide`: runs a wide command that CI cannot run, one at a time per machine, under the kernel lock.
- `hooks/wide-gate.sh`: refuses the command named by `AGENTIC_SDLC_GATE_WIDE` outside `gate wide`.
- `bin/fix-attempt` (`CI_FIX_MAX`, default 2) and `bin/review-due` (`REVIEW_DUE_EVERY`, default 4).
- Worker liveness: `WORKER STARTED` / `REPORT ... passed` / `BLOCKED`, a not-started deadline and a stall deadline.
- Ready is safe: flow marks the PR ready, waits until every required check has a completed run since ready (none skipped or pending), and only then merges.

## What to change in a repo

1. Pin the plugin: `.claude/settings.json` marketplace `ref` -> `v5.0.0`.
2. Pin the checks action: `uses: cdowin/agentic-sdlc/checks@v5.0.0`.
3. Put the repo's config in the `env` block of `.claude/settings.json` (`LAND_CHECK`, `AGENTIC_SDLC_GATE_WIDE`, `AGENTIC_SDLC_VERIFY`, `REVIEW_DUE_EVERY`, `CI_FIX_MAX`, `CLOUD_WORKER_START`, ...). Run the `chief-of-staff-setup` skill to write it.
4. Make CI run on draft PRs (no `if: draft != true` on a required job: GitHub counts a skipped required check as passing). Keep slow jobs in a heavy lane that runs when the PR is ready, behind 1 aggregate required check.
5. In `flow` calls: `agent_types` keys are `lead`, `builder`, `lander`, `reviewer`; `gate` (the fast check) is required; `converge_gate`, `claims`, `claimed_at`, `started_at`, `answers`, `max_load`, `cpus` are refused. Answer a question on the issue, then run flow again.
6. Repo-local agents or skills that name a removed agent or workflow: switch to the v5 role.
