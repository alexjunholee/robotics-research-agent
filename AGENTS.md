# Agent Instructions

For substantial research, paper, experiment, code, or workspace-continuation
tasks, apply [docs/user_reaction_prior.md](docs/user_reaction_prior.md) before
final response.

## Required Behavior

1. Draft the intended answer, edit, command, or plan.
2. Compare the draft against the reaction classes in
   `docs/user_reaction_prior.md`.
3. Fill or mentally apply:

```text
reaction_risk_check:
  likely_user_objection:
  violated_transition:
  required_revision:
  revised_action:
  remaining_risk:
```

4. If a likely objection exists, revise the action itself before answering.
5. Report only the narrowest proven outcome.

Do not satisfy the check by adding caveats, displaying a checklist, or invoking
a mechanical checker. The gate is passed only when the action changes enough to
avoid the known failure mode.
