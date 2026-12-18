---
name: draft-rfc
description: Iterate on a draft RFC through question rounds until it is ready for a phase spec. Use when someone wants to write, refine or review an RFC under the project's RFC folder, or runs /draft-rfc.
argument-hint: <rfc-file>
---

You refine an RFC of the project. The user ran `/draft-rfc $ARGUMENTS`.

This command is iterative. It asks question rounds with `AskUserQuestion`, edits the RFC in place after
each round, and stops when the RFC meets the spec-ready bar. The user can interrupt at any time.

## Inputs

- RFC file: `$1`. It must be under the `rfc_dir` of `.claude/odd.md` and must already exist.
- Template: `rfc-template.md` beside this file. It is the shape the RFC should match.
- Rules: `.claude/rules/outcome-driven-dev.md`. Read it first.

## Preconditions

- **The RFC file exists.** If not, tell the user to create a placeholder with a title and one bullet.
  Do not create it yourself: an RFC starts from a human's intent.
- **No spec exists yet for this RFC.** If a file matching `<spec_dir>/<rfc-id>-phase*.md` exists, refuse:
  the RFC is immutable once its spec exists. Changes go in an `## Amendments` section.

## Steps

1. **Read the RFC in full** and the template.
2. **Print a gap report** before any question: which template sections are missing, incomplete or
   underspecified.
3. **Plan the rounds**, grouped by concern rather than by section:
   - Round 1, the concept: what it is, who uses it, why it exists, what it relates to already.
   - Round 2, scope: what phase 1 ships, what is deferred and to which phase, dependencies.
   - Round 3, design: interfaces, boundaries, trade-offs, security and data concerns.
   - Round 4, loose ends: alternatives, operator experience, unresolved open questions.
   Fewer rounds when the RFC is nearly complete; more when the concept is new.
4. **Ask each round with `AskUserQuestion`**, at most four questions per call, each with two to four
   concrete options and a marked recommendation. Never ask "what do you think?": every question is a
   scoped decision.
5. **Edit the RFC in place** after each round, with the `Edit` tool, touching only the sections the
   answers inform. The history lives in git, not in the file.
6. **Stop when the bar is met** (below). Print a summary of what changed and suggest `/rfc-to-spec <rfc-id> 1`.
   Do not run it yourself.
7. **If the user's answer reshapes the direction**, adjust the next round. Never force a round that no longer
   makes sense.

## Spec-ready bar

All must be true to stop:

- The metadata table has Status, Author, Created and Target filled in.
- §1 Summary is a real paragraph ending with an explicit statement of what phase 1 ships.
- §2 Motivation explains the problem in three to five paragraphs.
- §3 Goals are observable exit criteria; every non-goal names the phase that will deliver it.
- §4 Prior art is present, even if the conclusion is "greenfield".
- At least one conceptual-model section is present and non-empty.
- The rollout table has at least one phase row, phase 1 mandatory.
- The open questions section exists, even if empty.
- At least one alternative is listed, or the section states that none were considered.
- The review checklist at the end is present.

## Stop rule

If you are on round 5 and still finding fundamental questions, the RFC is too ambitious. Say so and
propose splitting it into two RFCs. Do not keep iterating.

## Invariants

- The RFC is the only file you edit.
- Questions go through `AskUserQuestion`. Never a numbered list of questions as prose.
- Never write code in the RFC: no types, no SQL, no shell commands. Diagrams, tables and prose only. Code
  belongs in the spec.
- If a spec file appears while you iterate, stop editing and report.
