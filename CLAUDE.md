# Claude Instructions

For substantial research, paper, experiment, code, or workspace-continuation
tasks, use `docs/user_reaction_prior.md` as a mandatory pre-response gate.

## How To Apply It

1. Draft the intended answer, edit, command, or plan.
2. Compare the draft against the reaction classes in
   `docs/user_reaction_prior.md`.
3. Apply:

```text
reaction_risk_check:
  likely_user_objection:
  violated_transition:
  required_revision:
  revised_action:
  remaining_risk:
```

4. If a known user objection is likely, revise the action itself before
   answering.
5. Report the narrowest proven outcome, including verification still needed.

This is not a style guide and not a request for longer answers. The check is
passed only when the work changes enough to avoid the likely failure mode.
