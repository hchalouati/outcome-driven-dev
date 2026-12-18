# Outcome-driven development

This file is for any AI coding agent working in a repository that follows outcome-driven development.
It does not depend on a particular tool. Read it first, then the files it points to.

## The method in short

Work is planned as **outcomes**: things that become true for a user or a caller once a pull request is
merged. Each outcome is proven by commands whose exit code decides. An outcome is done when its
acceptance commands exit 0, not when someone says so.

The layers are:

1. **RFC** (`docs/rfcs/<id>-<slug>.md`): why a change exists. Written by a human. Immutable once its spec
   exists; later changes go in an `## Amendments` section.
2. **Spec** (`docs/specs/<id>-<slug>-phase<N>.md`): decisions, contracts between outcomes, and an outcome
   table of three to eight rows. One spec per phase.
3. **Pull request**: one per outcome. Its state is the state of the work.

A **fix** needs no RFC and no spec: a failing test at the lowest level that shows the bug, the fix, a pull
request. A fix becomes an outcome only if it changes a contract, a schema or a documented behaviour.

There are no stories and no tasks.

## Rules you must follow

- **Outcome table.** Each row has: the outcome (what is true once merged), acceptance commands, expected tests
  with their level, paths it must not change, and its dependencies.
- **Tests first.** Write the expected tests, run them, and see them fail for the reason the row describes.
  Then implement until they pass.
- **Verification ladder.** Test each behaviour at the lowest level that can prove it: 0 static, 1 unit,
  2 boundary, 3 UI, 4 full suite. Heavy levels run on an isolated machine or in CI, never on a shared
  environment.
- **Stay inside the row.** Never touch a path listed under "must not change". If the outcome needs it, record
  a question instead of editing it.
- **Reversible defaults.** When a question is reversible, take the default, write it down under "Questions and
  defaults" in the pull request, and continue. Stop only for an irreversible action: production changes,
  deletion, spending money, changing a published contract, touching a security boundary.
- **Independent review.** The author never approves its own change. A reviewer posts a comment starting with
  `Review verdict: approve` or `Review verdict: request-changes`, on the last commit.
- **Pull request naming.** Title `<type>(<scope>): <subject>`, 72 characters at most, imperative. The body
  carries the trailer `Outcome: <id>` and the result of each acceptance command.
- **Fail fast.** Before a long run (benchmark, migration, batch, paid API), run the smallest case that could
  make it fail, state the expected duration and the stopping result, and check the first results before
  waiting for the end.
- **Measures come from git and pull request history**, never from hand-written status reports.

## Project configuration

Each project keeps its own values in `.claude/odd.md`: paths, naming, the command for each verification
level, the reviewer and merger, the heavy-run location, and the irreversible actions. Read it before running
any command. Never invent a command: use the ones it lists.

If `.claude/odd.md` does not exist, the project has not adopted the method yet. Do not create the RFC or spec
folders on your own initiative: report it, and ask whether to set it up. The setup consists of copying
`rules/outcome-driven-dev.md` to `.claude/rules/`, filling `templates/odd.md` for the project, and creating
`docs/rfcs/` and `docs/specs/`.

## Workflows

The package has step-by-step instructions for each workflow in `skills/<name>/SKILL.md`. Read the matching
file and follow its steps. If your tool does not support skills, read the file as plain instructions.

| Want to                                                    | Read                                  |
| ---------------------------------------------------------- | ------------------------------------- |
| Understand the concept in depth                            | `skills/outcome-driven-development/SKILL.md` |
| Install the method in a repository                         | `skills/odd-init/SKILL.md`            |
| Refine an RFC through structured questions                 | `skills/draft-rfc/SKILL.md`, with `skills/draft-rfc/rfc-template.md` |
| Turn a ready RFC phase into a spec                         | `skills/rfc-to-spec/SKILL.md`, with `skills/rfc-to-spec/spec-template.md` |
| Deliver one outcome from its row to a pull request         | `skills/run-outcome/SKILL.md`         |
| Deliver the independent outcomes of a spec unattended      | `skills/nightly-run/SKILL.md`         |
| Implement one outcome as a dedicated agent                 | `agents/outcome-implementer.md`       |
| Review one pull request as an independent reviewer         | `agents/outcome-reviewer.md`          |

Where a skill says to ask the user a question with a structured question tool, and your tool has no such
tool, ask the question in plain text, one question at a time, each with a recommended answer.
