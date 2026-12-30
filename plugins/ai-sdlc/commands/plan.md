---
description: Stage 3 - turn an approved spec into an implementation plan via superpowers:writing-plans, challenge it once, and stop at the Plan gate.
argument-hint: [path-to-approved-spec | defaults to the current spec]
---

Create the implementation plan for the approved spec: **$ARGUMENTS**
(If no path is given, use the approved spec from the current pipeline.)

Run Stage 3 of the `ai-sdlc:feature-pipeline` skill:

1. Confirm the spec has been approved (Spec gate passed). If not, stop and say so.
2. Invoke `superpowers:writing-plans` on the approved spec to break it into small,
   verifiable tasks with exact file paths and verification steps.
3. Dispatch the `ai-sdlc:spec-challenger` subagent once on the plan, with the spec
   and the code paths the plan touches. Fold in justified findings; list rejected
   ones with a one-line reason.
4. Choose the execution mode by the Stage 4 rules.

Then **STOP at the Plan gate**: present the plan path, task count, files it touches,
the challenger's verdict, your changelog, and the execution mode with its reason.
Wait for approval before `/implement`.
