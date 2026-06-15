# Distribution Scope

This repository is the portable distribution of the user reaction prior.

## Include In Git

These files are intended for public or shared repository distribution:

- `README.md`
- `AGENTS.md`
- `CLAUDE.md`
- `.github/copilot-instructions.md`
- `DISTRIBUTION_SCOPE.md`
- `docs/user_reaction_prior.md`
- `docs/user_reaction_prior_manual.md`

They explain the role of the reaction prior, how humans should install it, how
bots should read it, and how future agents should apply the pre-response gate.

## Do Not Include In Git

The following source-harness materials are intentionally excluded:

- raw conversation logs;
- reconstructed conversation corpora;
- reading packets and micro-batches;
- generated reports;
- private worklogs and task ledgers;
- local validation scripts;
- local skill packs;
- smoke-test artifacts;
- project-specific paper, experiment, or repository state.

Those materials may have informed the rule, but they are not needed for normal
operation. The portable artifact is the correction distribution and the gate
derived from it.

## Rule For Future Additions

Add a file only if a new reader or bot needs it to understand, install, apply,
or maintain the reaction prior.

Do not add a file merely because it was useful during the original analysis.
