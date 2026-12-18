# RFC <id> — <title>

| Field      | Value                           |
| ---------- | ------------------------------- |
| Status     | Draft                           |
| Author     | <name>                          |
| Created    | <YYYY-MM-DD>                    |
| Target     | <what this RFC scopes>          |
| Supersedes | —                               |
| Related    | <links to related RFCs, if any> |

## 1. Summary

One or two paragraphs: what this RFC introduces, in its own terms. End with a bullet list of the
capabilities it delivers, and an explicit statement of what phase 1 ships and what is deferred.

A reviewer who reads only §1 and §3 should leave with the right mental model.

## 2. Motivation

The problem this solves for users or callers. What is broken or missing today. Three to five
paragraphs. Link upstream RFCs this one depends on and downstream RFCs that will depend on it.

## 3. Goals and non-goals

### 3.1 Goals (phase 1)

Each goal is an observable exit criterion: when every bullet holds, phase 1 is done.

- <goal>

### 3.2 Non-goals (phase 1)

Each non-goal is pinned to a named future phase. "Never" is acceptable. "We do not know yet" is an
open question, not a non-goal.

- **<non-goal>.** Phase <N>.

## 4. Prior art

What already exists that this RFC relates to, and how:

- **Reused**: <existing component> — <how this builds on it>.
- **Replaced**: <existing component> — <why this supersedes it>.
- **Orthogonal**: <existing component> — <why this does not touch it>.

If the RFC is greenfield, say so and name the components that were considered and are not affected.

## 5. Conceptual model

The mental model this RFC introduces: entities, relationships, lifecycle. Written before any
implementation detail. If every other section were deleted, §1, §3 and this section should still say
what the feature is and why it exists.

Use sub-sections (5.1, 5.2, …), one per distinct concept.

## 6+. Feature-specific sections

Add one section per distinct concern, only when it has a reason to exist. Common choices:

- Architecture overview: which components change and how they depend on each other.
- Interface contracts: between components, between processes, between teams.
- Security and trust boundaries: who can see what, where secrets live, what the threats are.
- Operational considerations: observability, rollback, quotas, cost.

## <N>. Rollout plan

| Phase | Scope                                      | Artifacts               | Status |
| ----- | ------------------------------------------ | ----------------------- | ------ |
| 1     | <what phase 1 delivers; ties back to §3.1> | This RFC and phase-1 spec | Draft  |
| 2     | <what phase 2 delivers>                    | Phase 2 RFC             | Future |

Each phase is an independent RFC and spec pair. A phase that is just "more of phase 1" is not a phase.

## <N>. Open questions

Each question is a real decision this RFC cannot make alone, with what is at stake and a proposal if
there is one.

1. **<question>.** <what is at stake>. Proposal: <leaning, if any>.

`/draft-rfc` iterates on this section. `/rfc-to-spec` resolves every row in the spec's decisions table.

## <N>. Alternatives considered

- **<alternative>.** Rejected, or deferred, or considered. <why, in one or two sentences>.

## <N>. References

- Internal documents: process rules, other RFCs, prior specs.
- External standards the RFC relies on.

---

## Review checklist for the author

- [ ] Does §1 make the scope obvious in one paragraph?
- [ ] Is every §3.1 goal an observable exit criterion?
- [ ] Is every §3.2 non-goal pinned to a named future phase?
- [ ] Does §4 separate reused from replaced prior art?
- [ ] Would a newcomer understand the concept after reading §1 to §5?
- [ ] Is every open question a real decision?
- [ ] Does every alternative have a concrete reason it was not chosen?
- [ ] If authentication, tenancy, secrets or data retention are touched, are they addressed explicitly?
