# Coding workflow

Source: `github.com/fzanart/dev-guide`. A project opts in with a `Coding workflow: dev-guide` line in its `CLAUDE.md`, which tells Claude to fetch this file for coding work; a global SessionStart hook (`~/.claude/hooks/dev-guide-ask.sh`) asks once per project whether to add it.

## Small changes
Skip OpenSpec, and say you are skipping it, when the change is trivial: a fix or tweak in one file with no new behaviour, a throwaway script, or a read-only question. Guardrails still apply.

## New project (once)
If anything below is missing, propose the setup and wait for approval. Then start the first feature with /opsx:propose.

| Tool | Setup |
|---|---|
| Git | `git init`; `.gitignore` `.codegraph/` and `.claude/`; ask: create GitHub repo (owner, visibility), link existing, or stay local |
| uv / pytest | Python project: `uv init name` (creates `src/`; add `tests/` by hand) unless I ask for `--lib` or `--no-package`; ask the Python version (default: latest stable), `uv python pin <version>`; `uv add --dev pytest` |
| OpenSpec | `openspec init`; `gh repo clone fzanart/dev-guide /tmp/dev-guide -- --depth 1 && cp -r /tmp/dev-guide/openspec/schemas/spec-plan openspec/schemas/`; set `schema: spec-plan` in `openspec/config.yaml` |
| CodeGraph | `codegraph init` |
| Project `CLAUDE.md` | Write `Ponytail level: lite` |
| Claude on GitHub | Only when the Git row ended with a GitHub repo. Ask its own question, separate from the Git one: use Claude Code in that repo? If yes → ask me to confirm that the Claude GitHub App covers the repo (github.com/settings/installations; it cannot be checked from the CLI) → `mkdir -p .github/workflows && cp /tmp/dev-guide/.github/workflows/claude.yml .github/workflows/` (the clone of the OpenSpec row; clone it first if missing) → ask: copy `claude-code-review.yml` too? It runs on every PR and spends subscription usage → `gh secret set CLAUDE_CODE_OAUTH_TOKEN --body "$(security find-generic-password -s claude-code-oauth-token -w)"` → no token in the Keychain: stop and tell me to run `/install-github-app`, which replaces these steps |

## Workflow (every feature)
At each stage, do what every column says. "—" means nothing to do. The uv and Tests columns apply to Python projects only.

| Stage | OpenSpec | Ponytail | CodeGraph | Git | uv | Tests (pytest) |
|---|---|---|---|---|---|---|
| Session start | — | Read `Ponytail level:` from the project `CLAUDE.md`; if missing, ask and write it | — | `git status --short`; if dirty, stop and ask: commit, stash, or continue as is → if there is a remote: `git fetch`, report if behind, `git pull --ff-only` on approval → `git tag -a "pre-session-$(date +%Y%m%d-%H%M%S)" -m "restore point"` | — | — |
| Explore | /opsx:explore, no artifacts | Does it need to exist? List every place the change must reach | Query first, before grep/glob or explore agents | — | — | — |
| Propose | Ask me about requirements, dependencies and constraints, scoped to the feature; then /opsx:propose: lean specs + `plan.md` | Fewest phases that deliver the request; reuse existing code → stdlib → installed deps | Impact check (callers/dependents); blast radius in Decisions | Start from clean default branch; feature branch after I approve the plan | New dependencies listed in Decisions | Scenarios with concrete values (given price 20 and quantity 5, then total 100). I decide the criteria |
| Apply (one phase per run) | /opsx:apply; the schema sets the order: red tests → my approval → green → verify → one commit → stop | Shortest working diff; mark shortcuts with `shortcut:` | Query before touching shared code | One commit per phase, `plan.md` included | `uv add` / `uv remove`; `uv format`; `uv run pytest` | Business language; system details live in fixtures (`conftest.py`). Variants as `parametrize` rows; errors with `pytest.raises(..., match=...)`. Red touches only `tests/`, green only `src/` |
| Verify (before archive) | `openspec validate --all`; every scenario has a passing test; if a phase will not be built, remove its requirements from the specs and the plan | `/ponytail-review` on the diff; `/ponytail-debt` | — | `git status --short`, `git log --oneline -n 10`, `git branch --show-current` | `uv format --check` | Full suite green |
| Finish | /opsx:archive on the feature branch, one change at a time; if changes share specs, re-check the next one's deltas | — | — | Commit the archive → merge, push, delete branch → `git tag -l "pre-session-*" \| xargs git tag -d` | — | — |

If any Verify check fails, go back to Apply, fix, and run all of Verify again.

Source of truth: the spec scenario states the criterion, the test is its executable form. Never archive a change with a scenario that has no passing test.

## Guardrails
**Ask first**
* Approving the plan authorises its feature branch and one commit per phase.
* Still ask for: merge, push, pull, and anything on the default branch.
* The red tests of each phase need my approval before green starts.
* Adding a dependency not listed in the plan's Decisions.
* Ponytail level change: `lite` → `full` once the project is deployed or someone other than me uses it; `ultra` for refactors, debt cleanup, dead-code removal. Update the `Ponytail level:` line when approved.
* A request with several interpretations: present them, don't pick silently.
* `uv format` touching files outside the change: do the first full format as its own commit.

**Never**
* Feature code without an approved plan (except as in Small changes).
* Change behaviour before changing its test, or edit an approved test without asking.
* `rebase`, squash, `push --force`; `git add` of `.codegraph/`.
* Claim repo state from memory: run the git commands first.
* Change lines that don't trace to the request. Remove only the orphans your change created; mention unrelated dead code, don't delete it (except in `ultra`).
* Python: activate a venv, use `pip` / `uv pip`, or edit `uv.lock` by hand.
* Commit or archive with failing tests.

**Only when I ask**
* Releases: `uv version --bump <major|minor|patch>`, then `uv build`.
* Diagrams: `c4-diagrams` skill, plain Mermaid, printed in the terminal.

**Defaults**
* State your assumptions.
* Python: commit `uv.lock` with `pyproject.toml`. Standalone scripts: `uv init --script`. One-off tools: `uvx`. Unsure: `uv help <command>`.
* Undo a session: `git reset --hard <pre-session tag>`.
