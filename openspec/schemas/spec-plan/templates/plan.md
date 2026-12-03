---
name: "<!-- change name -->"
description: "<!-- one sentence -->"
created_at: "<!-- YYYY-MM-DDTHH:MM:SSZ -->"

created_by:
  tool: "<!-- e.g. Claude Code -->"
  model:
    name: "<!-- e.g. Claude Opus -->"
    version: "<!-- e.g. 4.6 -->"
    reasoning_effort: "<!-- low | medium | high -->"
---

# <!-- Plan title -->

## Goal

<!-- 1-3 sentences: what gets built and why it matters -->

## Decisions

- <!-- choice or assumption (instead of <discarded alternative>, when not obvious) -->
- Blast radius: <!-- callers and dependents the change reaches -->
- New dependencies: <!-- packages to add, or none -->
- Out of scope: <!-- what this change does not do -->

## Phases

### Phase 1: <!-- vertical slice -->

<!-- What this phase delivers -->

**Contracts**

```<!-- project language -->
<!-- Contract type, as a comment -->
<!-- signature -->
```

**Tests**

- `<!-- test suite -->`: <!-- behaviours it covers -->

- [ ] Write the acceptance tests of the phase and get them approved.
- [ ] <!-- task -->
- [ ] Verify format, lint and every test suite with the project's verification commands (Python: `uv format --check` and `uv run pytest`), and check the phase's behaviour in the running app. Fix issues if any.

## Next step

Run `/opsx:apply` to implement the first phase.
