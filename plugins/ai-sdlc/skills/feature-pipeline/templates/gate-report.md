# Gate report template

## Decision block
For every question to the human, inside a gate report or on its own.

**Decision <N>: <question in plain words>?**
- Situation: one concrete example (what a user does, what happens), then the
  cause in at most two sentences.
- (<N>A) <option>: <effect for users or the system>. (<N>B) <option>: <effect>.
- Recommendation: <N>A or <N>B, because <reason>.

Give a decision the room it needs: never shorten an example or an effect to save
space. On its own, end with the exact replies, for example "Reply 1A or 1B."

## Gate report
The reader may not have seen this ticket for days: the report must let them act
without opening another file. No label, code name or ID the reader has not seen
without saying what it is. Link artifacts instead of pasting them. Aim for about
one screen. A longer report usually means too many decisions: say so, and propose
splitting the work.

### <Gate> for <ticket key>: <work in plain words> - <N open decisions | ready to approve>
**What you approve.** (2 lines) Link, what it does, and what changed since the last
gate.
**Open decisions.** Numbered decision blocks, most important first.
**Judgment calls (veto any you disagree with).** (1 line each, at most 5; link the
full list if longer) Choices made without the human, and review findings not acted
on: what, why, the cost to undo.
**Checks.** (1 line per check) The gate's checks from the table below, as
`<check>: <result>`, failed or partial results first. Then `Not checked: <gap and
why>` for anything that matters and could not be verified.
**Your action.** (1 line) The gate's replies. Approving takes every recommendation
and judgment call the human does not change, for example "approve, but 1A".

| Gate | What you approve | Checks | Your action |
|---|---|---|---|
| Lite-lane | the lite note, and why the issue is lite | each lite criterion: size, one package, no excluded area, one approach | approve / full lane / changes |
| Spec | the spec | challenger verdict and findings folded in; every acceptance criterion has a Behavior line; every "If ..." line has a done check | approve / changes / re-challenge |
| Plan | the plan: task count, files, execution mode and its reason | challenger verdict and findings folded in; every spec requirement has a task; every task names a test; a hook enforces the comment rule, or not | approve / changes |
| Review-loop | the PR, ready to merge: rounds used, why the loop stopped, what changed | CI; Copilot rounds and threads still open; human comments answered; the spec's done checks, run, with results | done (you merge) / continue with <what> |
