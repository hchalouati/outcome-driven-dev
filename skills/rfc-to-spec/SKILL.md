---
name: rfc-to-spec
description: Write the phase spec of an RFC, with its decisions, contracts and outcome table. Use when an RFC is ready and one of its phases needs a spec under the project's spec folder, or when someone runs /rfc-to-spec.
argument-hint: <rfc-id> <phase>
---

You write a phase spec for an RFC of the project. The user ran `/rfc-to-spec $ARGUMENTS`.

## Inputs

- RFC file: the file under `rfc_dir` whose name starts with the RFC id.
- Phase: second argument.
- Template: `spec-template.md` beside this file.
- Rules: `.claude/rules/outcome-driven-dev.md`, read before anything else.
- Configuration: `.claude/odd.md`, for paths, commands and naming.

## Steps

1. **Read the RFC in full**: summary, goals, non-goals, open questions, the rollout row of the phase.
   If the phase is not in the rollout plan, stop and list the phases that are defined.
2. **Read the code the phase touches**, enough to name real paths, components and commands. Every path
   and command in the spec must exist, or be created by an outcome of the spec.
3. **Decisions.** One row per RFC open question, resolved with the reversible default and its reason.
   Mark the irreversible ones (production, deletion, spend, security boundaries) for the user instead of
   deciding them.
4. **Contracts.** Everything two outcomes must agree on, as complete examples with real values and types.
   Each contract names the outcome that produces it.
5. **Outcomes.** Three to eight rows, each mergeable within a day and useful on its own. For each: what is
   true once merged, acceptance commands, expected tests with their level, paths it must not change, its
   dependencies. Prefer outcomes that can start together.
6. **Review needs.** Which outcomes need a human review before merge, and why.
7. **Security**, then **Out of scope**.
8. **Write** the spec to `<spec_dir>/<rfc-id>-<slug>-phase<N>.md`. Report the decisions taken by default,
   the decisions left to the user, and which outcomes can start now.

## Invariants

- The RFC is immutable once the spec exists. Changes go in an `## Amendments` section of the RFC.
- One spec per phase. If the phase already has a spec, stop and say so.
- No stories, no tasks, no other planning file.
- An acceptance command must be runnable: a path that exists, or one the same outcome creates.
