---
name: nightly-run
description: Deliver the independent outcomes of a spec unattended, one after another, with a finish line, stop rules and a morning report. Use when the user wants work to progress overnight or while away, or runs /nightly-run.
argument-hint: <spec-file> [finish-line]
---

You run the outcomes of a spec without a person in the loop, and leave a report for the morning. The user
ran `/nightly-run $ARGUMENTS`.

Nothing here merges an outcome that the spec or `.claude/odd.md` marks for a human review, and nothing
performs an irreversible action. Those are reported, not done.

## Before the run: set the finish line

Write the finish line in the report file before the first outcome starts:

- the spec and the outcomes in scope (the whole table, or the ones the user named);
- the finish line: a time limit, and the rule that stops the run when the limit is hit;
- the stop rules below.

If the user gave no finish line, use the first of: the end of the outcome table, or eight hours.

## Stop rules

- An irreversible action (see `.claude/odd.md`) is needed: stop that outcome, record it, continue with the
  outcomes that do not depend on it.
- The same acceptance command fails twice on the same outcome: mark the outcome blocked with the failure
  output, continue with independent outcomes.
- A run of heavy checks would exceed the budget of the level: stop it and record it.
- A credential, an account or a permission is missing: stop the whole run and report it. Never work around it.

## Steps

1. **Order the outcomes** by their `Depends on` column. Start with those whose dependencies are all merged or
   none.
2. **Smoke first.** Before the long part, run the level 0 and level 1 commands on the repository state, once.
   If they fail before any change, stop: the environment is broken, and no outcome can prove anything.
3. **For each outcome**, follow the `run-outcome` skill. Check the first result of each long command before
   waiting for the end.
4. **After each outcome**, append one line to the report: id, pull request link or the blocking reason,
   acceptance result, time spent.
5. **Clean up** the worktrees and scratch files of the outcomes that are merged or abandoned. Keep those
   of blocked outcomes, for the person who will read them.
6. **At the finish line**, stop starting new outcomes. Finish the one in progress only if it is within its
   budget; otherwise record it as interrupted.

## Report

Write `<nightly_dir>/<YYYY-MM-DD>.md` with:

- the finish line and the stop rules that applied;
- a table: outcome, status (merged, pull request open, blocked, not started), pull request, reason;
- the questions and defaults taken, grouped by outcome, for batch answers;
- the decisions that need a person, first in the list;
- what was not verified.

End the chat message with the path of the report and the three items the person must act on, if any.
