# Spec — <Feature> (phase <N>)

| Field   | Value                                 |
| ------- | ------------------------------------- |
| RFC     | `<rfc_dir>/<id>-<slug>.md`            |
| Phase   | <N>                                   |
| Status  | Draft                                 |
| Process | `.claude/rules/outcome-driven-dev.md` |

## 1. Decisions

One row per open question of the RFC.

| Question | Decision | Reason | Default or user decision |
| -------- | -------- | ------ | ------------------------ |
|          |          |        |                          |

## 2. Contracts

What two outcomes agree on before either starts: endpoint shapes, file formats, table columns, event
names. Each contract is a complete example with real values and types, and names the outcome that
produces it.

## 3. Outcomes

| #   | Repo or path | Outcome | Acceptance | Expected tests (level) | Must not change | Depends on |
| --- | ------------ | ------- | ---------- | ---------------------- | --------------- | ---------- |
| 1   |              |         |            |                        |                 |            |

Acceptance cells hold commands whose exit code decides. Expected tests cells hold one line per test
case, with its verification level from the ladder.

## 4. Review and security

Controls, threats, audit events, secrets and data retention the outcomes must respect. The outcomes that
need a human review before merge, and why.

## 5. Out of scope

What this phase does not deliver, with the reason and the phase that will.
