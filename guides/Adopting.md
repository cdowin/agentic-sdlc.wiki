# Adopting

This page is for a team lead who wants a team to use the kit. It says what the kit gives you,
what your organization adds, what your team owns, and the 1 step that onboards a repo.

## The 3 layers

| Layer | Owner | Where it lives | Changes how |
|---|---|---|---|
| Kit | the kit maintainers | this repo, installed as a plugin | a kit release |
| Org overlay | your organization | your plugin marketplace: 1 skill or plugin that adds to the kit | your org's release |
| Repo overlay | each team | the repo itself | a PR in the repo |

A rule lives in the lowest layer that is true for it. A rule for every repo goes in the kit. A
rule for your company goes in the org overlay. A rule for 1 repo goes in that repo.

## What each layer holds

| Part | The kit gives | Your org adds | Your team owns |
|---|---|---|---|
| Lenses: what a reviewer checks | 11 lenses with stable rule IDs ([`LENSES.md`](https://github.com/cdowin/agentic-sdlc/blob/main/plugin/skills/LENSES.md)) | a named owner for each lens; org rules for a lens (data classes, approved crypto) | repo lenses in `.agents/skills/lens-<name>/` |
| Gates: what CI enforces | stack packs: the tool rule and starter config for each gate rule; the `ratchet` check | your scanners (SAST, image scan) and their limits | the lint config and `.quality-ratchet` that `quality-setup` writes; lower counts over time |
| Review rules that are not a lens | the reviewer loads `CONSTITUTION.md` and `.claude/review-lens.md` | org rules every repo must state | `CONSTITUTION.md`: the domain rules only this repo has |
| Agents and workflows | 10 agents, `plan`, `wave`, `flow`, `split`, `review-batch` | where agents may run; which models | the gate command and the regression command you pass to a wave |
| Make targets | the names: `lint`, `validate`, `ratchet` | none | the commands behind them |
| Skills | the kit skills | org skills (work intake, release, brand) | repo skills in `.agents/skills/` |

## The lenses

| Lens | Prefix | Owner role | Runs on |
|---|---|---|---|
| `code-patterns` | CP | tech lead | any change to code |
| `code-quality` | CQ | tech lead | any change to code |
| `robustness` | RB | tech lead | code that calls another system, reads input or runs unattended |
| `security` | SEC | security lead | authn, authz, input handling, secrets, transport or config |
| `privacy-compliance` | PC | compliance lead | code that stores, moves, shows or deletes personal or regulated data |
| `design-system` | DS | UX designer | a new or changed UI component, style or token |
| `ui-patterns` | UI | UX designer | a screen, menu, form or editor |
| `visual-layout` | VL | UX designer | how a page, slide or document looks |
| `usability-review` | UX | UX designer | a task a person does on a screen |
| `accessible-content` | AC | accessibility lead | anything a person reads or uses on a screen |
| `plain-language` | PL | technical writer | text a person reads |

The kit sets an owner role. Your org names the person for each role. Until then, a lens is a
draft: it runs, and its owner reviews it before your org relies on it.

Each rule has a `Check` column. `gate` means a tool checks it in CI, so the reviewer skips it
where CI runs that tool. `review` means a person or an agent judges it.

## Onboard a repo: 1 step

Run skill `quality-setup` in the repo. It:

1. Finds the stack (`node-ts`, `react-ts`, `python`, `java`, `helm-terraform`).
2. Measures `main`: the ratchet counts and the lint counts.
3. Writes the lint config at today's counts. No rule starts red, and no rule is turned off.
4. Adds `make lint`, `make validate` and `make ratchet`, and the CI step
   `cdowin/agentic-sdlc/checks` with `checks: ratchet`.
5. Adds the missing sections to `CONSTITUTION.md`.
6. Lists what your team must write itself.

A second run changes nothing. After the first run, CI fails when a count goes up. A count that goes
down is lowered with `RATCHET_WRITE=1 make ratchet` in the same PR.

## What your team writes after onboarding

1. **Domain rules** in `CONSTITUTION.md`: the rules only your repo has. Example: "every database
   call goes through 1 module", "row-level security decides who sees a row".
2. **Local detail for review rules.** Example: which data in your repo is personal data, for the
   `PC` lens.
3. **Exceptions** with a reason, next to the rule they bend.
4. **A repo lens**, only when a group of rules has 1 owner and a trigger of its own.

## Write a repo lens

Make `.agents/skills/lens-<name>/SKILL.md`. It has the frontmatter of a skill and 3 sections:

```markdown
## Lens
- Prefix: HR
- Owner: HR data steward
- Trigger: a change to candidate or feedback data
- Packs: none

## Rules
| ID | Rule | Severity | Check |
|---|---|---|---|
| HR-1 | Interview feedback is visible only to the panel and the hiring team | critical | review |

## Checklist
- [ ] HR-1 Feedback visibility
```

Pick a prefix no kit lens uses. Write a rule only when a reviewer can show evidence: a count, a
quote, a file and line, or a tool result. Never reuse an ID: a removed rule stays, with severity
`retired`.

## Example: a TypeScript repo

```text
$ (agent) run skill quality-setup
stack: node-ts, react-ts
measured: magic-number 412 lines in 96 files; long-file 41 files
wrote: eslint.config.js rules at today's counts; .quality-ratchet (137 rows)
added: make lint, make validate, make ratchet; .github/workflows/ci.yml step "checks: ratchet"
CONSTITUTION.md: added "Rules we enforce by gate", "Rules a reviewer judges", "Ratchet"
your team writes: domain rules; PC detail (which fields are personal data)
```

## Example: a Python repo

```text
$ (agent) run skill quality-setup
stack: python
measured: magic-number 88 lines in 31 files; ruff PLR2004 88, PLR0915 14, C901 9
wrote: pyproject.toml [tool.ruff.lint] select += PLR2004, PLR0915, C901 at today's counts; .quality-ratchet
added: make lint, make validate, make ratchet; CI step
your team writes: domain rules; SEC detail (which endpoints are public)
```

The numbers above show the shape of the report. Your repo gives its own.

## Questions

- **Our GitHub Enterprise cannot reach github.com actions.** Copy `checks/checks.sh` into the repo
  (for example `scripts/ci/checks.sh`, with the kit version in its header), point `CHECKS_SH` at it,
  and run `make ratchet` in a CI job you already have.
- **Our CI is not GitHub Actions.** Run `CHECKS=ratchet sh checks/checks.sh` as a step. It needs
  only `sh`, `git`, `awk`, `sed` and `grep`.
- **A rule does not fit our stack.** Write the exception in `CONSTITUTION.md` with a reason. Ask
  the lens owner to change the rule when the exception repeats.
- **Who decides a lens change?** The lens owner of your org for your org overlay. The kit
  maintainers for the kit text.
