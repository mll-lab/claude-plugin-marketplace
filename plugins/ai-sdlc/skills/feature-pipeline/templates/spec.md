# Spec template

Adds to the design doc that `superpowers:brainstorming` writes. Keep its parts
(intent, goals and non-goals, constraints, approaches, the decided parts of the
how, what is left to the builder) and add the sections below. Its "Approaches"
part is the options record; its list of your own calls becomes "Judgment calls".

Length: a small change up to about 1,000 words, a project up to about 2,000. Above
about 2,500, propose a split of the feature or say why it needs the length. Cut
repetition, not content: copy every edge-case and error condition exactly, and
never shorten, widen or merge conditions to save words. State each fact once and
point to it from other sections.

Write for a reviewer who has worked on other things since the ticket started:
conclusion first, plain words, no label or ID without saying what it is. Explain
the problem with one concrete example (what a user does, what happens, what should
happen), then the cause in at most three sentences. Drop a section that has nothing
to say; never leave it empty.

## Summary
What changes, for whom, and why. End with what the approver must check or decide.

## Behavior
One testable line per requirement: "When <trigger>, the system shall <response>".
For errors and edge cases: "If <unwanted condition>, then the system shall
<response>". For state rules, a small table (state, event, result) may replace
the lines. List exact texts the change fixes (UI copy, texts the model reads,
analytics events) here, once.

## Design (part of brainstorming's decided how)
The decided parts of the how. Name what is costly to change later: stored data,
public APIs, and contracts with other systems (fields, names, error codes). Give
exact names and paths where other code binds to them. No code bodies.

## Judgment calls
Only choices worth a veto, and assumptions nobody has checked: the choice, its
visible effect, the cost to undo it. Point to the section that holds the detail.

## Risks and rollout
Security, privacy, data migration, feature switch, rollback.

## Done checks
Each check: a command, a named test, or an observation, with its expected result.
At least one check per "If ..." line in Behavior. Mark the checks that need a
human.

## Later
Designs kept for later: one line each, with a link. They are not in scope.

## Leave out
History of the discussion, a tour of the repository, code, full schemas, pasted
evidence (link it), the ticket text again, generic goals ("must not crash"), task
order, review logs.
