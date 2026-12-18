# Outcome-driven development: project configuration

The skills of the `outcome-driven-dev` package read this file. It is the only place where the project
says which commands, paths and conventions apply. Replace every `TODO` value; a skill that meets a
`TODO` stops and asks for it.

## Paths

| Key          | Value                  |
| ------------ | ---------------------- |
| rfc_dir      | `docs/rfcs`            |
| spec_dir     | `docs/specs`           |
| nightly_dir  | `docs/nightly`         |
| scratch_dir  | `/tmp/odd`             |

## Naming

| Key            | Value                                                           |
| -------------- | --------------------------------------------------------------- |
| outcome_id     | `<rfc>-<n>`, for example `0045-3`                               |
| branch         | `<rfc>-<n>/<slug>`; outside an RFC `<type>/<slug>`               |
| commit_format  | `<type>(<scope>): <subject>`, 72 characters at most, imperative |
| scope_hint     | the crate, package or directory the change lives in, never an RFC number |

## Verification commands

Each command must exit 0 on success. Use the exact command the project runs, not a description.

| Level | Key              | Command                                 |
| ----- | ---------------- | --------------------------------------- |
| 0     | static           | `TODO`                                  |
| 1     | unit             | `TODO`                                  |
| 2     | boundary         | `TODO`                                  |
| 3     | ui               | `TODO`                                  |
| 4     | full             | `TODO`                                  |

Local hooks (optional):

| Hook       | Command                                | Scope                 |
| ---------- | -------------------------------------- | --------------------- |
| pre-commit | `TODO`                                 | touched modules only  |
| pre-push   | `TODO`                                 | whole project         |

## Heavy runs

| Key             | Value                                                                 |
| --------------- | --------------------------------------------------------------------- |
| heavy_runner    | `none` (run levels 2 to 4 in CI) or the command that starts an isolated machine, for example `TODO` |
| heavy_forbidden | `TODO`: where heavy commands must never run (for example a shared staging stack) |

## Review and merge

| Key          | Value                                                                  |
| ------------ | ---------------------------------------------------------------------- |
| reviewer     | `agent` (the `outcome-reviewer` agent) or `human`, or `TODO`           |
| merge        | `agent` (merges once the reviewer approves and checks pass) or `human` |
| human_gates  | `TODO`: changes that always need a person, for example schema migrations, billing, auth |

## Irreversible actions

Actions that always stop the work and wait for a person: `TODO` (production deploys, data deletion,
spend, changes to a published contract, security boundary changes).
