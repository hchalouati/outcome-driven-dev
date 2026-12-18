---
name: outcome-driven-development
description: Explains outcome-driven development (RFC, phase spec, outcome table, one pull request per outcome, verification ladder, independent review) and how the outcome-driven-dev skills fit together. Use when someone asks what outcome-driven development is, how to plan work as outcomes, why there are no stories or tasks, or which skill to run next.
---

# Outcome-driven development

Outcome-driven development plans software work as **outcomes**: things that become true for a user or a
caller once a pull request is merged, each proven by commands whose exit code decides. It replaces
stories and tasks, which describe activity, with checks that describe results.

## The idea in one paragraph

A change starts as an RFC that says why it exists. A phase spec turns the RFC into decisions, contracts
between pieces of work, and a table of three to eight outcomes. Each outcome is one pull request, merged
within a day, with an acceptance command that is either green or not. An agent takes one outcome,
writes the failing tests first, implements until they pass, and opens the pull request. An independent
reviewer decides the merge. Nothing is "in progress" in a status field: the state of the work is the
state of its pull request.

## Layers

| Layer        | File                                  | Answers             | Written by                   |
| ------------ | ------------------------------------- | ------------------- | ---------------------------- |
| RFC          | `docs/rfcs/<id>-<slug>.md`            | why                 | a human, refined by Q&A      |
| Spec         | `docs/specs/<id>-<slug>-phase<N>.md`  | what, and in what order | an agent, validated by a human |
| Outcome row  | a row of the spec's outcome table     | what is true once merged | the spec                     |
| Pull request | one per outcome                       | the state of the work | the agent that takes it      |

## What an outcome is

An outcome is written from the point of view of a user or a caller:

- Good: "A user can rename a branch from the CLI and the old name stops resolving."
- Not an outcome: "Add a rename function." (That is a task.)
- Not an outcome: "Refactor the storage module." (That is an activity with no visible result.)

Every outcome has:

- **Acceptance**: commands whose exit code decides. "Done" means they exit 0.
- **Expected tests**: each test case with the lowest verification level that can prove it.
- **Must not change**: paths and contracts owned by another outcome.
- **Depends on**: outcomes that must merge first. Empty by default, so most outcomes can start together.

## Contracts

When two outcomes must agree (an HTTP response shape, a file format, an event name), the agreement is
written in the spec before either starts. A contract is a complete example with real values and types.
The consumer builds against the contract while the producer is still in progress.

## Verification ladder

Behaviour is tested at the lowest level that can prove it:

0. **Static** (seconds): formatting, lint, type checks on the touched code.
1. **Unit** (minutes): use cases against stubbed dependencies.
2. **Boundary**: adapters against a real local dependency, contract tests.
3. **UI**: the user journeys of the touched area, end to end in a browser.
4. **Full suite**: everything, before a phase closes.

A fix ships a test at the level that would have caught its bug. Tests are written first and must be seen
failing.

## Fixes are not outcomes

A bug needs no RFC and no spec: a failing test that shows the bug, the fix, one pull request. It becomes
an outcome only when it changes a contract, a schema or a documented behaviour.

## Questions and defaults

An agent does not stop for every open question. It takes the reversible default, writes it in the pull
request under "Questions and defaults", and continues. A person is asked only for the irreversible:
production changes, deletion, spending money, changing a published contract, touching a security boundary.
Questions are answered in batch, not one at a time.

## Ownership and merge

- The agent that takes an outcome delivers it: code, tests, acceptance, pull request, green checks.
- An independent reviewer (a separate agent or a person) posts a `Review verdict:` comment. The merge
  waits for an approval on the last commit.
- Checks that did not run are not passes. Pushing after a rebase starts new checks.

## Why no stories or tasks

Stories and tasks multiply planning documents that drift from the code. An outcome table is short, sits
next to the decisions it depends on, and each row can be checked by a command. Progress is measured from
git and pull request history, not from a board someone must update by hand.

## Which skill to run

| You want to                                              | Run                                  |
| -------------------------------------------------------- | ------------------------------------ |
| Set the method up in a repository                        | `/odd-init`                          |
| Turn an idea into an RFC through structured questions    | `/draft-rfc <rfc-file>`              |
| Turn a ready RFC into a phase spec with its outcome table | `/rfc-to-spec <rfc-id> <phase>`      |
| Deliver one outcome from its row to a pull request       | `/run-outcome <spec-file> <n>`       |
| Deliver the independent outcomes of a spec overnight     | `/nightly-run <spec-file>`           |

Read `.claude/odd.md` in the project before running any of them: it holds the commands and conventions
the skills use.

## Fail fast

Before any long run (a benchmark, a migration, a batch job, a paid API), run the smallest case that could
make it fail, state the expected duration and the result that would stop the run, and watch the first
results. Scale up only when the previous step passed.

## Adopting it gradually

You do not need every piece on day one. A reasonable order:

1. Write the outcome table in a spec for the next feature, with acceptance commands.
2. Add the verification levels and the review rule.
3. Add the RFC step once features are large enough to need a "why" written down.
4. Add the nightly run once acceptance commands are reliable.
