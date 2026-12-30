---
description: Run the full feature-delivery pipeline for a Jira issue, pausing at the human review gates (Spec gate, Plan gate, Review-loop gate).
argument-hint: <jira-issue-id e.g. AI-123>
---

Drive the complete **Feature Factory** pipeline for: **$ARGUMENTS**

Follow the `ai-sdlc:feature-pipeline` skill as the source of truth, running
every stage in order:

0. Intake the Jira issue `$ARGUMENTS` and choose the lane (lite or full). For a
   lite issue, steps 1-4 become one short note -> **STOP at the Lite-lane gate** ->
   implement directly; then continue at step 5.
1. Spec via `superpowers:brainstorming`.
2. Adversarial challenge via the `ai-sdlc:spec-challenger` subagent, fold in
   justified findings -> **STOP at the Spec gate**.
3. Implementation plan via `superpowers:writing-plans`, one challenge of the plan,
   and the execution mode -> **STOP at the Plan gate**.
4. Implementation via `superpowers:subagent-driven-development` (or
   `superpowers:executing-plans` only if trivial), in the mode approved at the
   Plan gate.
5. Open the PR with `gh pr create --base <integration branch>`, linking the issue.
6. Run the `ai-sdlc:copilot-loop` (max 5 rounds) -> **STOP at the Review-loop gate
   and report**.

Hard rules:
- **Do not cross a gate without explicit approval from me.** At the Lite-lane
  gate, the Spec gate and the Plan gate, wait for my approval. At the Review-loop
  gate, stop and report; do not merge.
- Announce each stage as you enter it. If a required superpowers or copilot skill
  is missing, stop and tell me rather than improvising.
- Honor the conventions when writing code in the repository, e.g. coding style, architecture patterns, and testing practices.

Begin at Stage 0.
