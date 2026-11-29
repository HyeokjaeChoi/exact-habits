# Rule-to-check table

Each repo rule and the check that holds it. Add a row when you add a rule.
Prefer a hard check (test, CI, ruleset, `permissions.deny`) to text.
The full reasoning is in [claude-md-plan.md](claude-md-plan.md).

## Mechanisms

| Mechanism | Strength | Reaches the model | Works for other agents |
|---|---|---|---|
| GitHub ruleset `protect-main` | hard, server | at push time | yes |
| CI workflow | hard after it is a required check | in PR checks | yes |
| `bun test` (`rules.test.ts`) | hard in CI and in the `pre-commit` hook | test output | yes |
| Git hooks (`.githooks/`, `scripts/gate.sh`) | hard after `git config core.hooksPath .githooks`; `--no-verify` skips them | hook output | yes |
| Claude Code hooks (`scripts/claude-hook.sh`) | hard, Claude Code only | stderr on exit 2 | no |
| `bun exact.mjs test web` | hard in the `pre-push` hook and in CI | hook output, PR checks | yes |
| `bun exact.mjs test macos`, `verify web\|ios\|android` | hard when run; manual | command output | yes |
| `permissions.deny` in `.claude/settings.json` | hard, Claude Code only | denial text | no |
| Path-scoped rule (`.claude/rules/code.md`) | context, not a check | yes, when a matching file is read or edited | by link only |
| hookify `block` | soft: fails open | only "Blocked by hook" | no |
| hookify `warn` | none for the model | no | no |
| AI review (`ai-review.yml`) | advisory, label-triggered | PR comment | yes |
| PR template (`.github/pull_request_template.md`) | text; `gh pr create --body` does not use it | only when the agent reads it | yes |
| Inline text in `AGENTS.md` | judgement | yes, each session | yes |

`[src]` hookify fails open. Its hook exits 0 on each error, and it loads rules from `.claude/` relative to the current directory.
`[doc]` "Permission rules are enforced by Claude Code, not by the model."

## Rules

Status: EXISTS, NEW, CHANGED, LATER.

| # | Rule | Mechanism | Status |
|---|---|---|---|
| 1 | Do not edit `exact.mjs`, `app.contract.d.ts`, `.exact/` | hookify `block-generated-files` | EXISTS |
|   |   | `permissions.deny`: three `Edit(...)` rules | NEW |
| 2 | Do not edit the generated block in `AGENTS.md` | hookify `block-exact-block-edit` (Edit) | CHANGED |
|   |   | hookify `block-agents-md-overwrite` (Write) | NEW |
|   |   | `bun test`: block is first, single, and has the pinned SHA-256 | NEW |
| 3 | `AGENTS.md` has 125 lines or fewer | `bun test` | NEW |
| 4 | `CLAUDE.md` has the same content as `AGENTS.md` | `bun test` | NEW |
| 5 | Each link in the index points to a file | `bun test` | NEW |
| 6 | Views use native symbol and colour roles only | `bun test`: lint of `**/*.contract` | NEW |
|   |   | `.claude/rules/code.md` | NEW |
|   |   | hookify `warn-contract-non-native` (human-visible) | CHANGED |
| 7 | Tests pass before a commit | CI `test.yml`: `scripts/gate.sh ci` runs `bun test` | CHANGED |
|   |   | `pre-commit` hook: `scripts/gate.sh fast` runs `bun test` | NEW |
|   |   | Claude Code `Stop` hook: `scripts/gate.sh check` on a dirty tree | NEW |
|   |   | hookify `warn-commit-without-tests` (human-visible) | CHANGED |
|   |   | `bun exact.mjs test macos` (manual) | EXISTS |
| 8 | Platform verify before a release | `bun exact.mjs verify web\|ios\|android` (manual) | EXISTS |
|   |   | CI: native check of the platform on each PR into `release/<platform>/**` | LATER |
| 9 | Change the seam only when the ticket names it; update `SPEC.md` in the same PR | AI review, criterion 2 | EXISTS |
|   |   | `.claude/rules/code.md` and inline text | NEW |
|   |   | judgement: doc only for "the ticket names it" |   |
|   |   | `bun test`: the generated `Sources` types match a snapshot (architecture check 4) | LATER: CI has an Exact checkout since #37. But `gate.sh ci` runs `bun test` before any build, so `app.contract.d.ts` (git-ignored) does not exist then. The check also needs a committed snapshot. Add the build step, the snapshot and the check in one ticket. |
| 10 | Keep each testId in `SPEC.md` | `bun exact.mjs test web` (`<page>.test.contract` taps by testId) | EXISTS |
| 11 | No bare `git stash`, no `git stash pop` | `permissions.deny`: four `Bash(...)` rules | NEW |
| 12 | No push to `main`; a PR is necessary | ruleset `protect-main` (PR, no force push, no deletion, no bypass actor) | EXISTS |
| 13 | Workflow steps 1-8 (ADR-0002, decision 1) | judgement: doc only | CHANGED text |
| 14 | One simulator for each parallel session | judgement: doc only | NEW text |
| 15 | A test does not end with a sheet open | `bun exact.mjs verify ios` reports the a11y tree as unread | EXISTS |
|   |   | `.claude/rules/code.md` | NEW |
| 16 | An image in a route header breaks the macOS header | judgement: doc only (`.claude/rules/code.md`) | NEW text |
| 17 | Think first, keep it simple, surgical changes, verify the goal | judgement: doc only | NEW text |
| 18 | English text uses STE | judgement: doc only | NEW text |
| 19 | Answers to the user are in Korean | user's global `CLAUDE.md`, plus inline text | EXISTS + NEW text |
| 20 | Layer import rules (`docs/agents/architecture.md`) | `bun test`: `use` and `members` paths of `.contract` files | EXISTS |
|   |   | `bun test`: `import` paths in `model/**` (data module, #26) | LATER |
| 21 | The data module does not read the clock | Exact refuses `Date.now` (`SPEC.md`) | EXISTS |
| 22 | `.contract` and `.ts` files have the standard format | `pre-commit` hook: `contract fmt` and `oxfmt` format the staged files | NEW |
|   |   | Claude Code `PostToolUse` hook: formats the edited file | NEW |
|   |   | CI: `oxfmt --check` for `.ts` | NEW |
|   |   | CI: `contract fmt --check` | NEW |
| 23 | `app.contract` and `app.ts` build with no error | `pre-commit` hook: `contract build app.contract --json --errors-only` | NEW |
| 24 | `.ts` files pass `oxlint` (default rules, `correctness` as errors) | `pre-commit` hook and CI: `oxlint` | NEW |
| 25 | The web tests pass before a push | `pre-push` hook: `scripts/gate.sh full` | NEW |
|   |   | CI: `bun exact.mjs test web` | NEW |
| 26 | The Exact checkout is at the commit in `.exact-commit` | `pre-push` hook: `scripts/gate.sh full` | NEW |
|   |   | CI: `scripts/gate.sh ci` | NEW |
| 27 | The dependencies match `bun.lock` | CI: `bun install --frozen-lockfile` | NEW |
| 28 | Do not skip the git hooks (`--no-verify`, `commit -n`); do not change `core.hooksPath` | Claude Code `PreToolUse` hook on `Bash` | NEW |
|   |   | a person or another agent: judgement, doc only |   |
| 29 | The git hooks are active in each clone | Claude Code `SessionStart` hook: `git config core.hooksPath .githooks`, `bun install` | NEW |
|   |   | a person: runs `git config core.hooksPath .githooks` one time |   |
| 30 | A ticket PR goes into `main` and is up to date with `main` | ruleset `protect-main`: `unit` required, branch up to date | EXISTS |
|   |   | judgement: the branch name `feat/<ticket>` is doc only |   |
| 31 | A `release/**` branch changes by PR only and is not deleted | ruleset `protect-release`: PR only, no deletion, `unit` required | EXISTS |
| 32 | Only a deploy key creates a `*/v*` tag | ruleset `protect-tags` | EXISTS |
|   |   | judgement: `release-tags` stays the only write deploy key; the bypass covers each deploy key | NEW text |
| 33 | Each PR has Summary, Evidence and Merge Danger; a `release/**` PR completes the checklist | `.github/pull_request_template.md` | NEW |
|   |   | judgement: AI review is advice, not a required check |   |
| 34 | Fix `main` first; then cherry-pick the fix into a PR to the release branch | judgement: doc only (by hand now) | NEW text |
|   |   | workflow: the label `backport-<platform>` opens the cherry-pick PR | LATER |

## Gate rules

- `scripts/gate.sh` holds the checks. The git hooks, the Claude Code hooks and CI call it.
- A hook fixes only deterministic problems (format). A hook does not start an LLM.
- A hook does not skip a check silently. If `node_modules` is missing, the hook fails and says `bun install`.
- A hook does not format a file that is only partly staged. It fails and names the file.
- The checks read the working tree, not the index.
- The `Stop` hook blocks one time for each stop. It does not format staged files.

## Ideas not adopted

| Idea | Decision | Reason |
|---|---|---|
| hookify block on `git push … main` | no | The ruleset already rejects the push. A regex cannot see the branch of a bare `git push`. |
| Block `git commit` on `main` | no | hookify sees the command text, not the branch. The ruleset stops the commit at the server. |
| Commit trailer | no | No tool reads a trailer. A squash merge already adds the PR number. |
| hookify warn on `SPEC.md` edits | no | A warn does not reach the model. testId edits are frequent. |
| `ask` rule `Edit(/AGENTS.md)` | optional | It puts a person in each `AGENTS.md` edit. It also stops headless runs. The owner decides. |
| Steiger | no | It reads TypeScript imports and `index.ts`, not `use` lines (ADR-0001, decision 3). |
| Biome | no | `oxfmt` 0.80.0 and `oxlint` run under Bun 1.4.2. Biome was the fallback only. |
| `oxlint --fix` in a hook | no | The ticket names format only. Add it when a fixable rule fails frequently. |
| Seam diff check in CI | later | It needs a parser for seam lines. AI review covers it now. |

