# outcome-driven-dev

Outcome-driven development for teams that build software with AI agents: plan the work as **outcomes**
with executable acceptance, one pull request per outcome, a verification ladder, an independent reviewer,
and an overnight runner.

The package is a Claude Code plugin. It ships skills, agents and rules, plus templates for the RFC, the
phase spec and the project configuration. It names no product, no stack and no company: each project
fills in its own commands and conventions in one file.

## What is inside

| Path                                   | Purpose                                                              |
| -------------------------------------- | -------------------------------------------------------------------- |
| `skills/outcome-driven-development/`   | Explains the concept and which skill to run. Start here.             |
| `skills/odd-init/`                     | Installs the method in a repository and writes its configuration.    |
| `skills/draft-rfc/`                    | Refines an RFC through structured question rounds.                   |
| `skills/rfc-to-spec/`                  | Turns a ready RFC phase into a spec with decisions and an outcome table. |
| `skills/run-outcome/`                  | Delivers one outcome from its row to a pull request.                 |
| `skills/nightly-run/`                  | Delivers the independent outcomes of a spec unattended, with a report. |
| `agents/outcome-implementer.md`        | Agent that owns one outcome end to end.                              |
| `agents/outcome-reviewer.md`           | Independent reviewer that posts a `Review verdict:` comment.         |
| `AGENTS.md`                            | Tool-neutral entry point for any AI agent (Codex and other agents that read it). |
| `rules/outcome-driven-dev.md`          | The process rule every skill follows. Copied into each project.      |
| `templates/odd.md`                     | Project configuration: paths, naming, verification commands, gates.  |
| `skills/draft-rfc/rfc-template.md`     | RFC template.                                                        |
| `skills/rfc-to-spec/spec-template.md`  | Phase spec template with the outcome table.                          |

## Install

In Claude Code, add the marketplace and install the plugin:

```
/plugin marketplace add <github-user>/outcome-driven-dev
/plugin install outcome-driven-dev@outcome-driven-dev
```

Or copy the folders by hand into `~/.claude/skills/` and `~/.claude/agents/`, and the rule into a
project's `.claude/rules/`.

## Adopt it in a repository

1. Run `/odd-init`. It discovers the build and test commands of the project, asks for the few values it
   cannot find, and writes `.claude/odd.md` and the RFC and spec folders.
2. Check that each verification command exits 0 on a clean checkout. Fix the configuration, not the
   commands, when one does not.
3. Write the first RFC by hand, or with `/draft-rfc`, then `/rfc-to-spec <id> 1`.
4. Deliver the first outcome with `/run-outcome`, and read its pull request before the second one.

## Customise it

Everything project-specific lives in `.claude/odd.md`. Change the values there, not the skills:

- **Paths** where RFCs, specs and nightly reports live.
- **Naming**: outcome id, branch, commit format.
- **Verification levels**: the commands for static checks, unit, boundary, UI and full suites.
- **Review and merge**: whether an agent or a person reviews, and who merges.
- **Human gates and irreversible actions**: what must always wait for a person.

The templates are starting points. Rename the sections, drop the ones you do not need, add your own.
Keep the principles of `rules/outcome-driven-dev.md` unless you have decided, on purpose, to drop one.

## Principles in brief

- A feature starts as an RFC, is pinned by a spec of three to eight outcomes, and each outcome is one pull request.
- An outcome is done when its acceptance commands exit 0. No status field says so.
- Tests are written first and seen failing, at the lowest level that can prove the behaviour.
- Agents take the reversible default and record it. People answer the irreversible questions, in batch.
- The author never approves its own change.
- Long runs are preceded by the smallest run that could make them fail.
- Measures come from git and pull request history, not from hand-written reports.

Read `skills/outcome-driven-development/SKILL.md` for the full concept.

## Status

Version 0.1.0. The method is used on a real project; the package is extracted from that practice and has
not yet been run on a second project. Expect rough edges in the templates. Issues and pull requests are
welcome.

## License

MIT. See `LICENSE`.
