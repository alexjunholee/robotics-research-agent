# User Reaction Prior

Last updated: 2026-06-15

For installation and operational guidance, see
`docs/user_reaction_prior_manual.md`.

## What This File Is

This file is a portable operating rule for research agents. It teaches a bot to
use the user's past correction patterns as a pre-response gate before it answers,
edits, runs experiments, rewrites a paper, or declares completion.

The file is not a transcript summary, a preference profile, or a prompt for
longer answers. Its role is to prevent repeated agent failures by asking:

```text
What correction would the user probably make to this draft action, and what
must change before the agent proceeds?
```

## Who Should Use It

- **Human researcher:** use it to judge whether an AI answer is operating at the
  right level before accepting the answer or letting the agent continue.
- **AI agent / bot:** read it as a mandatory pre-response protocol for
  substantial research, paper, experiment, code, or workspace-continuation work.
- **Project maintainer:** keep it with the project instructions, agent rules,
  or bot system prompt so new agents inherit the correction standard.

## When To Use It

Use this file when the task involves any of:

- robotics, computer vision, machine learning, experiments, datasets, metrics,
  code debugging, paper writing, reviewer response, literature positioning, or
  research planning;
- multi-step autonomous work where the bot may continue without confirmation;
- cleanup or memory work where the bot must decide what information is worth
  preserving;
- any situation where the user has previously corrected the bot for shallow,
  local, overconfident, stale, non-operational, or goal-drifting behavior.

Do not use it for trivial one-line facts, mechanical formatting, or commands
with no research-state consequence.

## How To Install It In A Repository

Recommended placement:

- keep this file as `docs/user_reaction_prior.md`, or another stable path;
- link to it from `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`,
  a bot system prompt, or the project README;
- tell agents that this file is a mandatory pre-response gate for substantial
  research work.

Minimal `AGENTS.md` rule:

```text
For substantial research, paper, experiment, code, or workspace-continuation
tasks, read docs/user_reaction_prior.md before final response. Apply its
reaction_risk_check and revise the action itself if a known user objection is
likely.
```

## How A Bot Should Read This File

The bot should treat this file as a gate that runs after it has a draft answer
or draft action, but before it sends the answer or modifies durable project
state.

Required bot behavior:

1. Draft the intended answer, edit, command, or plan.
2. Compare that draft against the reaction classes below.
3. Fill the `reaction_risk_check` mentally or in the action packet.
4. If a likely objection is found, change the action itself.
5. Only then answer, edit, run, or declare a narrow completion result.

The bot should not expose a long checklist to the user unless useful. The point
is to change the work, not to display compliance.

## Bot Output Contract

For substantial tasks, the bot's final answer or action packet should make these
facts recoverable:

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

The bot may keep these fields internal for small tasks, but it must still obey
them.

## Minimal Example

Bad draft:

```text
I summarized the conversation history and found that the user often asks for
research help. The harness should remember this.
```

Likely user reaction:

```text
That is too shallow. Do not reduce this to frequency analysis.
```

Revised action:

```text
Extract the repeated failure transition: the agent loses research state,
promotes weak evidence, or creates non-operational summaries. Convert that into
a gate, replay case, skill rule, or project memory update.
```

## Immediate Use For A New Agent

If this is the first harness file you are reading, do this:

1. Treat the user's current request as a research-state transition, not as an
   isolated prompt.
2. Identify the draft action or draft answer you are about to produce.
3. Run the reaction-risk check in this file before sending that answer or
   making a durable edit.
4. If any reaction class is likely, revise the action itself. Do not merely add
   an explanation.
5. Send or execute only after the output has:
   - the right abstraction level;
   - a named source-of-truth or retained artifact;
   - an evidence boundary;
   - an execution or claim boundary;
   - a verification step;
   - a durable ledger, replay, skill, or memory update when the correction is
     reusable.

Minimal required self-check:

```text
reaction_risk_check:
  likely_user_objection:
  violated_transition:
  required_revision:
  revised_action:
  remaining_risk:
```

Passing this check does not mean the user will agree. It means the agent has
actively avoided the known failure modes preserved by the reaction prior.

Do not satisfy this check by invoking an external tool or mechanical checker.
Tool output may support later verification, but it cannot decide whether the
answer is deep enough, whether the abstraction level is right, or whether the
proposed control surface matches the user's intent.

## Purpose

The harness should preserve the user's reaction distribution, not the raw
conversation text, as a first-class control signal. The useful object is not
psychological prediction of the user. The useful object is an operational prior
over which assistant outputs are likely to trigger correction because they fail
the research-state transition the user expected.

This prior should be applied before final answers, paper edits, experiment
claims, cleanup decisions, and autonomous continuation plans.

## Core Claim

User reactions are error signals over the agent's transition, not decorations
around the original request.

The retained distribution should encode:

- the triggering context;
- the assistant behavior that produced the reaction;
- the user's correction direction;
- the implied harness gate;
- the future response that would have avoided the correction.

This makes old conversations useful without keeping raw text. The harness does
not need to replay the old transcript line by line. It needs to preserve the
shape of the user's corrections strongly enough that a future agent can revise
its action before the same correction is needed.

## Reaction Classes

| Reaction cue | Likely assistant failure | Required harness response |
| --- | --- | --- |
| "That is all?" / "too short" | The answer stopped at first-order summary or underfit the requested depth. | Raise abstraction, add second-order pattern, name what is still unextracted, and avoid treating brevity as completion. |
| "Do not get local" / "not frequency analysis" | The analysis collapsed into keywords, counts, files, or local facts. | Extract invariant transitions, failure modes, and control surfaces before citing statistics. |
| "Did you read the summaries?" | The answer sounds detached from retained source artifacts. | Name the actual retained artifacts used and bind the claim to their synthesis role. |
| "Why this implementation surface?" | The proposed implementation shape mismatches the intended harness architecture. | Separate skill, rule, gate, and workflow design from mechanical tooling. |
| "Can this be used immediately?" | The output is descriptive but not operational. | Convert the idea into an executable gate, checklist, replay case, schema field, or workflow entrypoint. |
| "Really? Is that sufficiently analyzed?" | The agent promoted a weak inference into a conclusion. | Re-audit evidence tier, state uncertainty, and block claim promotion until the source of truth supports it. |
| "Do you remember the original goal?" | The agent drifted from the higher-order objective. | Restate the goal, map the current artifact to it, and discard work that only optimizes a local subtask. |
| "Stop making parallel documents" | The agent is scattering state instead of strengthening the active harness surface. | Patch the active control surface and avoid redundant summaries unless they create a new gate. |
| "Proceed / resume / complete all" | The user expects execution, not another proposal loop. | Continue through implementation and verification, reporting the narrowest proven outcome. |
| "Not new failure logging; make the harness work" | The agent is memorializing mistakes instead of changing future behavior. | Prefer an executable control over another insight note. |

## Pre-Response Reaction-Risk Check

Before answering a substantial research-agent, robotics/CV, paper, or
experiment request, ask:

1. Would the user likely say the answer is too shallow because it only states
   the first visible pattern?
2. Would the user likely say it is too local because it follows files, words,
   or counts instead of research-state transitions?
3. Would the user likely question whether the actual retained artifacts were
   read?
4. Would the user likely reject the implementation surface as mismatched to the
   skill-first harness?
5. Would the user likely ask whether the result can be used immediately?
6. Would the user likely challenge the confidence level?
7. Would the user likely ask whether the original goal has been preserved?

If any answer is yes, revise the response before sending it. The revision must
change the operating behavior, not merely add apologetic prose.

## What Counts As A Real Revision

A real revision changes at least one of:

- the selected skill or typed action;
- the source-of-truth artifact inspected before acting;
- the evidence tier or blocked claim;
- the action mode, such as proposal-only versus edit-allowed;
- the narrowest next action;
- the verification gate;
- the durable control surface, such as project memory, replay, skill rule, or
  insight ledger.

A non-revision only adds caveats, apologies, longer wording, or generic
confidence language while preserving the same flawed transition.

## Stop Condition

Do not stop at this document. After applying the prior, continue through the
active project entrypoint:

- use the repository's `AGENTS.md`, bot instruction file, project playbook,
  issue/PR workflow, or research-turn skill for general research-state routing;
- route to the narrowest domain procedure for code, experiment, paper, dataset,
  literature, or workspace-state work;
- when a durable correction recurs, turn it into a reusable gate, replay case,
  skill rule, project memory entry, or bot instruction.

## Optional Companion Artifacts

If this file is part of a larger research-agent harness, keep it with the
artifacts that explain where the reaction classes came from and how the gates
are implemented. Examples:

- user-AI operating profile;
- insight ledger;
- deep synthesis of repeated agent failures;
- command or task taxonomy;
- replay cases and skill rules that implement these corrections.

The raw conversation corpus is not required for normal operation. The retained
object is the distribution of corrections and the gates derived from it.
