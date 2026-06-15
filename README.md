# User Reaction Prior

A portable pre-response gate for research agents.

This repository teaches an AI agent to check a draft answer or draft action
against known user correction patterns before it responds, edits, runs
experiments, rewrites a paper, or declares completion.

The goal is not to make answers longer. The goal is to make agents change the
work before the user has to repeat corrections such as:

- too shallow;
- too local;
- not operational;
- weak evidence;
- wrong implementation surface;
- loss of the original goal.

## Start Here

- Read the rule: [docs/user_reaction_prior.md](docs/user_reaction_prior.md)
- Read the manual: [docs/user_reaction_prior_manual.md](docs/user_reaction_prior_manual.md)
- Check what is included and excluded: [DISTRIBUTION_SCOPE.md](DISTRIBUTION_SCOPE.md)

## Minimal Agent Instruction

Copy this into `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, or
another bot instruction surface:

```text
For substantial research, paper, experiment, code, or workspace-continuation
tasks, read docs/user_reaction_prior.md before final response. Apply its
reaction_risk_check after drafting the intended answer or action. If a known
user objection is likely, revise the action itself before answering. Do not
satisfy the check by adding caveats or by invoking a mechanical checker.
```

## Core Bot Contract

For substantial tasks, the bot should make these facts recoverable:

```text
object_under_truth_control:
source_of_truth_used:
evidence_boundary:
claim_or_execution_boundary:
reaction_risk_check:
  likely_user_objection:
  violated_transition:
  required_revision:
  revised_action:
  remaining_risk:
verification_performed_or_still_needed:
durable_update:
```

The bot may keep the fields internal for small tasks, but it must still obey
the gate.

## Repository Contents

- `docs/user_reaction_prior.md`: the actual operating rule.
- `docs/user_reaction_prior_manual.md`: installation and use manual.
- `AGENTS.md`: repository-level instruction for AI agents.
- `CLAUDE.md`: Claude-facing instruction surface.
- `.github/copilot-instructions.md`: GitHub Copilot-facing instruction surface.
- `DISTRIBUTION_SCOPE.md`: what belongs in this portable repo and what does not.

## Non-Goals

This repository does not include raw conversations, private research logs,
internal validation scripts, generated reports, or full source-harness state.
It is the portable behavior rule extracted from those materials.
