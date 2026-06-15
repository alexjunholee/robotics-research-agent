# User Reaction Prior Manual

Last updated: 2026-06-15

This manual explains how to install, read, and use
`docs/user_reaction_prior.md` in a repository or agent workflow.

## One-Sentence Purpose

`user_reaction_prior.md` is a pre-response gate for research agents. It makes a
bot revise its draft action before answering when the draft is likely to trigger
a known user correction such as "too shallow," "too local," "not operational,"
"weak evidence," or "you forgot the original goal."

## What To Copy Into A New Repository

Minimum:

- `docs/user_reaction_prior.md`
- one link to it from the repository's agent instructions

Recommended:

- `docs/user_reaction_prior.md`
- `docs/user_reaction_prior_manual.md`
- `AGENTS.md` for Codex-like agents
- `CLAUDE.md` for Claude-like agents
- `.github/copilot-instructions.md` for GitHub Copilot
- a README rule that tells humans what the bot instruction files do

## Minimal Agent Instruction

Copy this into the repository's bot instructions:

```text
For substantial research, paper, experiment, code, or workspace-continuation
tasks, read docs/user_reaction_prior.md before final response. Apply its
reaction_risk_check after drafting the intended answer or action. If a known
user objection is likely, revise the action itself before answering. Do not
satisfy the check by adding caveats or by invoking a mechanical checker.
```

## Human Quick Start

1. Put `user_reaction_prior.md` in a stable path such as `docs/`.
2. Link it from the repo's agent instruction file.
3. When asking an AI to do research work, say: "Use the user reaction prior
   before final response."
4. Reject answers that only summarize, add caveats, or display a checklist
   without changing the action.
5. When a new repeated correction appears, add it as a reaction class or a
   project-specific rule.

## Bot Quick Start

For every substantial task:

1. Read the user request and identify the draft answer, edit, command, or plan.
2. Read `docs/user_reaction_prior.md`.
3. Compare the draft against the reaction classes.
4. Fill this check internally or in the action packet:

```text
reaction_risk_check:
  likely_user_objection:
  violated_transition:
  required_revision:
  revised_action:
  remaining_risk:
```

5. If `likely_user_objection` is nonempty, change the action itself.
6. Continue through the repository's normal workflow: code review, experiment
   verification, paper edit, issue response, or project memory update.
7. In the final answer, report only the narrowest proven outcome.

## What The Bot Must Not Do

- Do not treat the file as a personality profile.
- Do not treat it as a request for longer answers.
- Do not expose a long compliance checklist unless the user asked for one.
- Do not invoke a mechanical checker and call the reaction check complete.
- Do not keep the same action and add apologies, hedges, or caveats.
- Do not create parallel summary documents when the active project surface
  should be updated.

## What A Good Bot Response Looks Like

Good behavior is not verbose behavior. Good behavior changes the work before
the user has to correct it.

Example:

```text
Draft risk: This answer only summarizes the old conversations.
Likely objection: too shallow / not operational.
Revision: Convert the repeated failure into a reusable gate and update the
agent instruction surface.
Final report: I updated docs/user_reaction_prior.md and linked it from
AGENTS.md. The new gate runs before final response and blocks shallow summaries.
```

## How To Maintain The Prior

Add or revise a reaction class when all conditions hold:

- the user correction recurs or would generalize across research projects;
- the correction points to a transition failure, not just wording preference;
- the new rule changes a future bot action;
- the rule can be checked before final response.

Each reaction class should include:

```text
reaction cue -> likely assistant failure -> required harness response
```

Do not add a class for one-off wording preferences, local typos, or purely
emotional comments with no operational consequence.

## Integration Patterns

### AGENTS.md

Use when Codex-like agents read repository instructions.

```text
Before final response on substantial research work, apply
docs/user_reaction_prior.md. Revise the action itself if the reaction-risk check
predicts a known user objection.
```

### CLAUDE.md

Use when Claude-like agents read project memory or repo guidance.

```text
Use docs/user_reaction_prior.md as a pre-response gate. It is not a style guide;
it decides whether the draft action is too shallow, too local, unsupported,
non-operational, or drifted from the original goal.
```

### Pull Requests

Use as a PR checklist item:

```text
- [ ] For AI-generated research work, the reaction-risk check was applied and
      any likely objection changed the action, not just the prose.
```

### Issues

Use as an issue template prompt:

```text
Before closing this issue, identify the likely user objection under
docs/user_reaction_prior.md and state what changed to address it.
```

## Success Criteria

The file is working when:

- agents stop returning shallow summaries for high-level synthesis requests;
- agents stop using counts or filenames as substitutes for meaning;
- agents name the source of truth before making claims;
- agents revise the implementation surface when the user wanted a skill, gate,
  replay, or workflow rather than a mechanical tool;
- agents report the narrowest proven outcome instead of broad completion;
- repeated corrections become durable rules rather than repeated apologies.

## Failure Signs

The file is not being used correctly when:

- the final answer says the reaction check passed but nothing changed;
- the bot presents the checklist instead of improving the action;
- the bot treats mechanical checker output as proof of research quality;
- the bot creates new documents instead of updating the active control surface;
- the user repeats the same correction in later turns.
