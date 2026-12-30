---
description: Stage 1+2 - brainstorm a spec from a JIRA issue, then run the adversarial spec-challenger and fold in justified findings. Stops for your approval.
argument-hint: <jira-issue-id e.g. AI-123>
---

Produce a reviewed spec for: **$ARGUMENTS**

Run Stages 0-2 of the `ai-sdlc:feature-pipeline` skill:

1. **Intake** - Fetch JIRA issue `$ARGUMENTS` (Atlassian Rovo MCP) and restate the
   problem, outcome, and constraints. Note open questions. Ask at once only a
   question that blocks the whole spec, for example a ticket that contradicts
   itself. Answer the rest while you write the spec or the lite note. Choose the
   lane; if it is lite, follow the skill's Lite lane instead and stop at the
   Lite-lane gate.
2. **Brainstorm** - Invoke `superpowers:brainstorming` to write the spec, with the
   Stage 1 changes in the skill (approach pick, question filter, no early stops).
3. **Challenge** - Dispatch the `ai-sdlc:spec-challenger` subagent (Opus) on the
   spec. Fold justified findings into the spec; list rejected ones with a one-line
   reason.

Then **STOP at the Spec gate**: present the revised spec, the challenger's verdict,
your changelog, and the "Judgment calls" list (veto any you disagree with). Wait
for me to approve, revise, or re-challenge. Do not start planning.
