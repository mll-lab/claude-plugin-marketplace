---
description: Stage 4 - implement the plan. Defaults to subagent-driven development; uses inline execution only for trivial changes.
argument-hint: [subagent | inline | auto (default)]
---

Implement the current plan. Mode: **$ARGUMENTS** (default: `auto`).

Run Stage 4 of the `ai-sdlc:feature-pipeline` skill:

1. Pick the execution mode:
   - `auto` (default) - use the mode approved at the Plan gate. Without a Plan
     gate, decide from the plan's complexity: choose **subagent-driven** unless the
     change is clearly trivial (roughly 1-2 tasks, single file / tightly scoped, no
     new abstractions, no cross-cutting concerns); state the mode and a one-line
     reason, and ask if it is borderline.
   - `subagent` - force `superpowers:subagent-driven-development`.
   - `inline` - force `superpowers:executing-plans`.
2. Run the chosen superpowers skill, letting it drive TDD and per-task review. Its
   final review diffs against the integration branch, not `main`. Skip its
   `superpowers:finishing-a-development-branch` step: `/pr-open` opens the PR.
3. On completion, sanity-check: tests pass, the diff matches the plan, no stray
   debug code. Honor the conventions of the current repository, e.g. coding style,
   architecture patterns, and testing practices.

Never pipe a repository-wide test run or a `git commit` through `tail` or `head` - the
failing package's block is in the middle, and a retry that goes green typically
overwrites the per-package log, so a piped-away failure is unrecoverable. Redirect to
a file and grep it (`… > /tmp/run.log 2>&1 || grep -nE "Failed:|FAIL|[0-9]+ failed"
/tmp/run.log`). If the repository preserves failure evidence, name the preserved path
in the task report; if a gate fails in a package your change does not touch, say so
rather than retrying in silence. See Stage 4 of the `ai-sdlc:feature-pipeline` skill.

Do not open the PR here - that's `/pr-open`.
