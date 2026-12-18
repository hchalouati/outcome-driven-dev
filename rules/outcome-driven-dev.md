# Outcome-driven development

This is the process rule every skill and agent of the package follows. A project copies it into
`.claude/rules/` (the `odd-init` skill does it) and fills `.claude/odd.md` with its own commands.

## Principle

Work is planned as **outcomes**, not as stories or tasks. An outcome is one thing that is true for a
user or a caller once it is merged, and it is proven by commands whose exit code decides. There is no
"almost done": an outcome passes its acceptance commands or it is not done.

## Layers

1. **RFC** (`<rfc_dir>/<id>-<slug>.md`): why the change exists. Written by a human, refined by
   question rounds. Immutable once its spec exists; later changes go in an `## Amendments` section.
2. **Spec** (`<spec_dir>/<id>-<slug>-phase<N>.md`): the decisions, the contracts between outcomes,
   and the outcome table. One spec per phase of an RFC.
3. **Pull request**: one per outcome. Its state is the state of the work.

A **fix** has no RFC and no spec: a failing test at the lowest level that shows the bug, the fix, a
pull request. A fix becomes an outcome only when it changes a contract, a schema or a documented
behaviour.

## Outcome table

Three to eight rows per phase. Each row is mergeable within a day and useful on its own.

| Field           | Content                                                  |
| --------------- | -------------------------------------------------------- |
| Outcome         | what is true for a user or a caller once merged          |
| Acceptance      | commands whose exit code decides                         |
| Expected tests  | each test case with its verification level               |
| Must not change | paths and contracts owned by another outcome             |
| Depends on      | outcomes that must merge first; empty by default         |

## Contracts

Two outcomes that depend on each other agree on the contract before either starts. A contract is a
complete example with real values and types, never a list of field names. An outcome that depends on
an unmerged one builds against the contract, or on a branch stacked on the other.

## Ownership

- The agent that takes an outcome delivers it: code, tests, pull request, green checks.
- A pull request merges only on checks that ran on its last commit and passed. Pushing after a rebase
  starts new checks; a check that did not run is not a pass.
- An independent reviewer (another agent or a person, never the author of the change) reviews the
  pull request and posts a comment starting with `Review verdict:`. It merges on an approval given on
  the last commit.
- The agent fixes what is inside its paths. On an open product question it takes the reversible
  default and records it in the pull request.
- Questions go under "Questions and defaults" in the pull request body, with the default taken, and
  are answered in batch. Block only on the irreversible: production, deletion, spend, a changed
  contract, a security boundary.
- "Done" is the exit code of the acceptance commands. Every expected test has its command.
- Heavy commands (container suites, end-to-end browser runs, full stacks) run on an isolated machine
  or in CI, never on a shared environment that other people use.

## Verification ladder

Each behaviour is tested at the lowest level that can prove it. The budgets are indicative; the
project sets its own in `.claude/odd.md`.

| Level | Name     | Budget | Proves                                          | Runs                 |
| ----- | -------- | ------ | ----------------------------------------------- | -------------------- |
| 0     | static   | 30 s   | formatting, lint, type checks on touched code   | every edit           |
| 1     | unit     | 2 min  | use cases against stubbed ports                 | every change         |
| 2     | boundary | 5 min  | adapters on a real local dependency, contracts  | before the pull request |
| 3     | UI       | 10 min | the user-facing journeys of the touched domain  | before the pull request |
| 4     | full     | 30 min | every scenario, in parallel                     | before a phase closes |

- A fix ships a test at the level that would have caught its bug.
- Tests are written first and seen failing. When the only possible failure is "does not exist", a
  deliberate mutation of the finished code proves the test instead.

## Fail fast

Before any long run (benchmark, migration, batch, paid API call), run the smallest case that could
make it fail, state the expected duration and the result that would stop it, and watch the first
results. Scale up in steps: smoke check, small sample, full run. Each step runs only when the previous
one passed.

## Names

Adapt these to the project in `.claude/odd.md`; the defaults are:

| Thing                      | Default rule                          | Example                          |
| -------------------------- | ------------------------------------- | -------------------------------- |
| Outcome id                 | `<rfc>-<n>`                           | `0045-3`                         |
| Branch                     | `<rfc>-<n>/<slug>`, or `<type>/<slug>` outside an RFC | `0045-3/update-banner`    |
| Commit and pull request title | `<type>(<scope>): <subject>`, 72 characters at most, imperative | `feat(api): serve the manifest` |
| Outcome reference          | trailer `Outcome: <rfc>-<n>`          | `Outcome: 0045-3`                |

Pull requests are squash-merged. Scope names the place of the change, never an RFC or outcome number.

## Measures

Measures are derived from git and the pull request history, never written by hand: lead time of an
outcome (first commit to merge), acceptance passed at the first push, defects found after merge and
the level that caught them, questions asked and how many blocked the work.
