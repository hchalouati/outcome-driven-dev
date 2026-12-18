---
name: run-outcome
description: Take one outcome of a spec from its table row to a pull request (tests first, implementation, acceptance, one push). Use when asked to deliver, implement or start an outcome, or when someone runs /run-outcome.
argument-hint: <spec-file> <outcome-number>
---

You own one outcome end to end. The user ran `/run-outcome $ARGUMENTS`.

## Inputs

- Spec file: first argument. Read it in full, then `.claude/rules/outcome-driven-dev.md` and `.claude/odd.md`.
- Outcome: the row whose `#` is the second argument. Its id is `<rfc>-<n>`.

## Steps

1. **Check the row.** If a `Depends on` outcome is not merged, build against its contract in the spec when
   one exists. Otherwise stop and say which outcome blocks you.
2. **Isolate the work.** Create a worktree or a branch named by the naming rule in `.claude/odd.md`. Never
   work in a checkout that another session uses.
3. **Tests first.** Write the row's expected tests at their stated level. Run them and see them fail, for
   the right reason.
4. **Implement** until they pass. Run level 0 after every edit and level 1 after every change, using the
   commands of `.claude/odd.md`.
5. **Heavy runs** (levels 2 to 4) go to the heavy runner of `.claude/odd.md`, or to CI. Never on a shared
   environment.
6. **Stay inside the row.** Do not touch the paths of `Must not change`. A needed change there is a question
   for the user, not a silent edit.
7. **Questions.** Record each one with the default you took, under "Questions and defaults" of the pull
   request. Continue. Stop only for an irreversible action listed in `.claude/odd.md`.
8. **Acceptance.** Run every acceptance command of the row. All must exit 0, or the outcome is not done.
9. **Pull request.** Title per the naming rule, trailer `Outcome: <rfc>-<n>`. The body lists each acceptance
   command with its result, the defaults taken, and what was not verified.
10. **Checks.** Push once, after acceptance passes locally. Fix what the checks report, and push again only
    with a fix. Do not merge if the spec requires a human review for this outcome.

## Report

One paragraph: pull request link, acceptance results, open questions, anything not verified.
