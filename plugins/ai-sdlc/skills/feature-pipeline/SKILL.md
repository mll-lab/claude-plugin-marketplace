---
name: feature-pipeline
description: The canonical end-to-end feature-delivery pipeline. Use when the user wants to take a Jira issue (or a described feature) from idea to a reviewed PR - e.g. "look at AI-123 and implement it", "ship this feature", "run the pipeline". Covers spec brainstorming, adversarial spec challenge, an implementation plan, subagent-driven or inline implementation, opening a PR, and a bounded Copilot resolution loop. This skill is the single source of truth that the /feature-ship orchestrator and the per-stage commands all defer to.
---

# Feature Factory pipeline

This skill defines the full pipeline for delivering a feature. It composes the
`superpowers` plugin's skills and adds two things superpowers does not: an
**adversarial spec-challenge** step (a fresh Opus subagent that attacks the spec)
and explicit **human review gates** at the points where the user wants to stay in
the loop.

## Prerequisites

- The **superpowers** plugin must be installed (provides `superpowers:brainstorming`,
  `superpowers:writing-plans`, `superpowers:subagent-driven-development`,
  `superpowers:executing-plans`). If a superpowers skill is missing, say so and stop
  rather than improvising a replacement.
- Stage 6 uses the **`ai-sdlc:copilot-loop`** skill, which drives
  Copilot directly via `gh` - no separate Copilot skill needs to be installed.
- Jira access (the Jira MCP tools, `mcp__*atlassian*`) for fetching the issue.
- `gh` CLI authenticated, for opening the PR.

## Operating principles

- **Stop at every gate.** A gate means: present what you have, then wait for an
  explicit human decision. Never cross a gate on your own initiative.
- **One stage at a time.** Announce which stage you are entering and why.
- **Defer, don't reinvent.** Inside a stage, invoke the named superpowers skill and
  let it run. This skill adds orchestration, the challenge steps, the gates, the lite
  lane, and the document templates; where it changes a superpowers skill's stops or
  formats, this skill wins.
- **Persist artifacts.** Keep the spec and plan as files in the repo (the superpowers
  skills already do this) so each stage has a durable input.
- **Respect repository conventions** when you (or a subagent) write code, honor the
  existing coding standards and practices as documented in the repository.

---

## Stage 0 - Intake

1. Resolve the Jira issue from the argument (e.g. `AI-123`). Use the Jira MCP
   tools to fetch the issue: title, description, comments, labels, linked
   issues/PRs, and acceptance criteria.
2. Restate the issue in 2-4 sentences: the problem, the desired outcome, and any
   constraints you found. Note open questions explicitly. Ask at once only a
   question that blocks the whole spec, for example a ticket that contradicts
   itself; answer the rest in the later stages.
3. **Move the issue to In Progress.** Use the Jira MCP to transition the issue to
   the team's started / "in progress" workflow state - pick the state whose *type* is
   `started` (commonly named "In Progress", but the exact name varies per team). If
   it is already in that state, leave it. Note the transition in your intake summary.
4. **Work in a worktree, set up the repo's way,** unless the human asks to work in
   the current checkout.
   - If the session already runs in a worktree (for example one a launcher created),
     use it.
   - Otherwise create one with Claude Code's built-in worktree feature (`EnterWorktree`,
     or `claude -w`), not with a plain `git worktree add`: only the built-in path runs
     the repo's `WorktreeCreate` hooks, which some repos use to link settings or env
     files.
   - Base it on the repo's **integration branch**: the one its `CLAUDE.md` names as the
     PR target (often `develop`). If `CLAUDE.md` names none, use the remote's default
     branch. GitHub's default branch is not always the integration branch, and the
     built-in worktree starts from the default branch, so when the two differ move
     the fresh branch before any work: `git fetch origin <integration branch> &&
     git checkout -B <branch> origin/<integration branch>`.
   - Then set it up: if the repo's `CLAUDE.md` documents setup steps (install, env
     files), follow them; otherwise run the repo's normal install from its
     lockfile. Do not reinstall git hooks per worktree: worktrees share the main
     clone's hooks.
   - Name the branch by the repo's branch-naming rule, if it has one.
5. **Choose the lane.** Read the code the issue touches, then classify it:
   - **Lite** when all of these hold: about 100 changed lines or fewer (tests,
     translations, changesets and generated files do not count); one package or
     service; no change to stored data, a contract with another system, security,
     privacy, permissions, or deployment, infrastructure or runtime configuration;
     and only one sensible approach.
   - **Full** otherwise, or when in doubt.
   Say which lane and why in the intake summary.

## Lite lane

For an issue classified as lite, replace Stages 1-4 with:

1. **One short note** in the repo's spec location, in the form of
   [templates/lite-note.md](templates/lite-note.md) (150-300 words), plus one line
   on why the issue counts as lite. No brainstorming, no spec challenge, no
   separate plan, no plan challenge.
2. **>>> Lite-lane gate <<<** Report in the form of
   [templates/gate-report.md](templates/gate-report.md) and STOP. Then:
   - If the human approves, implement (step 3).
   - If the human asks for the full lane, continue at Stage 1 and use the note
     as the seed for brainstorming.
   - If the human asks for changes, revise the note and present it again.
3. **Implement directly** in this session, test first where the repo has tests. Do
   not dispatch per-task subagents: for a small change the handoff costs about as
   much as the edit. If the work turns into a long test-and-fix loop, hand that
   loop to one subagent on a cheaper model.
4. If the change grows past the lite criteria, stop and say so at once; the human
   decides between finishing as lite and switching to the full lane.

Then continue with Stage 5 (PR) and Stage 6 (review loop) as usual. The PR
description states in one line that the issue ran in the lite lane, why, and
the final size (`git diff --numstat`, without tests and generated files). If
the size is past the lite criteria, say so there. The Review-loop gate still
applies.

## Stage 1 - Spec (brainstorm)

Invoke **`superpowers:brainstorming`** with the intake summary as the seed, with
these changes to its own stops:

- **Approach: the human picks when it matters.** If there are two or more real
  options that differ in architecture (data model, which service owns the logic,
  a new dependency, a contract with another system), present them in one message
  as a decision block ([templates/gate-report.md](templates/gate-report.md)), and
  wait for the pick. If there is one
  sensible way, state it and its reason in the spec and go on.
- **Other questions: decide by default.** Answer from the ticket, the code and the
  repo's conventions first. If the ticket gives no reason for the change, ask for
  it. Otherwise ask only when a wrong choice is hard to undo after merge (data, a
  contract, something published), costs money, touches privacy or security, or
  conflicts with the acceptance criteria. Make every other call yourself and
  record it in the spec under "Judgment calls", with its reason, so the human can
  veto it at the gate.
- **No other stops before the Spec gate.** Apart from the approach pick and the
  questions above (one at a time), do not stop: do not play back parts of the
  design, do not dispatch a review subagent (Stage 2's challenger is the review),
  do not ask for approval of the spec, and do not start
  `superpowers:writing-plans` (Stage 3 does that after the Spec gate). The human
  reads the whole spec once, at the Spec gate.

Write brainstorming's design doc with the additions in
[templates/spec.md](templates/spec.md) (about 1,000 words for a small change,
2,000 for a project, with its content rules).

Output of this stage: a saved spec/design document.

## Stage 2 - Adversarial challenge

1. Dispatch the **`ai-sdlc:spec-challenger`** subagent (Opus) with the spec document
   and [templates/spec.md](templates/spec.md) as input. It returns a structured
   critique with severity-tagged findings (BLOCKER / MAJOR / MINOR / QUESTION) and
   an overall verdict.
2. Triage the critique:
   - **Justified findings** -> fold the fix into the spec. Edit the spec document
     in place.
   - **Unjustified or out-of-scope findings** -> note them with a one-line reason
     for not acting, so the human can see what was considered and rejected.
3. Produce a short changelog: what the challenge surfaced and what you changed.

### >>> Spec gate <<<

Report in the form of [templates/gate-report.md](templates/gate-report.md), then
**STOP**. A re-challenge re-runs Stage 2 (`/spec-challenge`). Do not proceed to
planning until the human approves.

## Stage 3 - Implementation plan

Once the spec is approved, invoke **`superpowers:writing-plans`** on the approved
spec. It breaks the design into small, verifiable tasks with exact file paths and
verification steps. Use writing-plans' own plan format.

Output: a saved implementation plan.

Then:

1. **Challenge the plan once.** Dispatch the `ai-sdlc:spec-challenger` subagent with
   the plan, the spec, and the code paths the plan touches. Fold justified findings
   into the plan; list rejected ones with a one-line reason. Do not challenge the
   revised plan again.
2. **Choose the execution mode** by the Stage 4 rules. This answers the execution
   question that `writing-plans` asks at its end; do not ask the user separately.

Make sure the plan's `## Global Constraints` states the repository's comment rule as one
line. Implementers and task reviewers then treat it as a task requirement, not as
background from `CLAUDE.md`. If the repository has no hook that measures comment
density, warn the user in your plan report that the rule is not enforced.

### >>> Plan gate <<<

This is the last stop before any code is written. Report in the form of
[templates/gate-report.md](templates/gate-report.md), then **STOP**. Do not start
implementing until the human approves.

## Stage 4 - Implementation

Decide the execution mode from the plan's complexity:

- **Default - subagent-driven.** Use **`superpowers:subagent-driven-development`**.
  Choose this unless the change is clearly trivial.
- **Inline (rare; writing-plans calls it "Native").** Use
  **`superpowers:executing-plans`** only when the change is
  genuinely small: roughly 1-2 tasks, a single file or tightly scoped area, no new
  abstractions, no cross-cutting concerns.

The mode was chosen and approved at the Plan gate; a borderline call is flagged
there. Let the chosen superpowers skill drive TDD and per-task review, with two
changes: its final whole-branch review diffs against the integration branch from
Stage 0, not `main`; and when it offers `superpowers:finishing-a-development-branch`,
skip that skill and go on to Stage 5, which opens the PR. Never merge locally.

When implementation completes, run a final sanity check: tests pass, the diff
matches the plan, no stray debug code, and the spec's done checks pass. List the
done checks that need a human for the Review-loop gate.

**Never pipe a repository-wide test run or a `git commit` through `tail` or `head`.**
On a large repo the useful lines are in the middle: the failing package's block sits
between hundreds of lines of passing output, so `tail` shows you the closing summary,
`head` shows you the start, and neither shows you the failure. Redirect to a file and
grep the file:

```bash
git commit -F /tmp/msg > /tmp/commit.log 2>&1 || grep -nE "Failed:|FAIL|[0-9]+ failed" /tmp/commit.log
```

This matters most for the run you cannot reproduce on demand. A retry that goes green
usually **overwrites** whatever per-package log the build tool kept, so a failure you
piped away is gone for good. Real case: five recorded sightings of two load-sensitive
flakes each lost the failing test name exactly this way.

Two habits that follow from it:

- If the repository preserves failure evidence of its own, **name the preserved path in
  the task report**. A reviewer who cannot see your terminal can still read the
  artefact.
- If a repo-wide gate fails in a package your change does not touch, **say so
  explicitly** instead of retrying in silence. An unattributed retry is how a flake
  stays undiagnosed for months.

## Stage 5 - Open the PR

1. Ensure all work is committed and the branch is pushed.
2. Create the PR with `gh pr create --base <integration branch>` - the same branch
   the worktree was based on in Stage 0. Always pass `--base`: without it the PR
   targets GitHub's default branch, which in some repos is the release branch.
   Write the body in the form of [templates/pr-description.md](templates/pr-description.md);
   if the repository has its own PR template, that one wins. Link the Jira issue
   (e.g. `Closes AI-123` if your Jira<->GitHub link uses that, otherwise the URL).
3. Report the PR URL.

## Stage 6 - Copilot resolution loop

Hand off to the **`ai-sdlc:copilot-loop`** skill. It requests Copilot's review
where the repo does not start one by itself, and runs a **bounded loop of at most
5 rounds**: pull Copilot's threads, fix and reply to justified ones, push back
politely on unjustified ones, resolve all threads, and let Copilot re-review -
stopping when there are no actionable threads left or after 5 rounds.

**One push per round, and two places the human gets asked.** Each round finishes every
thread before a single push - never one thread at a time. The loop otherwise runs
unattended, with two exceptions: if a *human* has commented on the PR (Copilot's thread
fetch filters those out, so the skill looks for them separately), it asks them to add
everything they want before pushing that round; and before the loop reports, it asks
whether they have manual adjustments they want in before the PR is finalized. Both exist
to collect a batch rather than push a commit per request.

### >>> Review-loop gate <<<

When the loop ends, report in the form of
[templates/gate-report.md](templates/gate-report.md), then **STOP**. Include what the
user asked for at the pre-finalize pass; threads pushed back on are judgment calls.
Items can stay open only if the 5-round cap was hit. The user decides whether to
merge or continue manually.

---

## Quick reference

| Stage | Skill / agent invoked | Gate |
|-------|-----------------------|------|
| 0 Intake | Jira MCP; lane choice | Lite-lane gate (lite lane only) |
| 1 Spec | `superpowers:brainstorming` | none; asks you to pick the approach only when there are real architecture options |
| 2 Challenge | `ai-sdlc:spec-challenger` (Opus subagent) | Spec gate |
| 3 Plan | `superpowers:writing-plans`, then `ai-sdlc:spec-challenger` on the plan | Plan gate |
| 4 Implement | `superpowers:subagent-driven-development` (or `:executing-plans`) | - |
| 5 PR | `gh pr create --base <integration branch>` | - |
| 6 Review loop | `ai-sdlc:copilot-loop` | Review-loop gate |

---

## Post-merge cleanup (run after you merge)

This runs **after the Review-loop gate**, once *you* have merged the PR - merging is always your
decision and is never part of the automated `/feature-ship` run. The `/git-cleanup`
command invokes this. Goal: get your local checkout back onto an up-to-date base
branch and remove the now-merged branch (and any worktree), without ever touching
unmerged work.

1. **Confirm the PR is merged.** Resolve the PR (from the argument, or the current
   branch's PR) and read its state and branches:
   `gh pr view <pr> --json state,mergedAt,baseRefName,headRefName`. If it is **not**
   merged, stop and say so - delete nothing.
2. **Update the base branch.** Check out the PR's base - `baseRefName`, i.e. whatever
   the PR was merged into (`develop`, `main`, a release branch, ...), not a hardcoded
   default - and pull: `git checkout <base> && git pull`. Your local base now includes
   the merged change.
3. **Remove the worktree, if the pipeline used one.** Find it with `git worktree
   list`, then `git worktree remove <path>` and `git worktree prune`. You must not be
   standing inside the worktree when you remove it.
4. **Delete the merged local branch.** `git branch -d <headRefName>`. If the PR was
   squash- or rebase-merged, git won't recognize the branch as merged and `-d` will
   refuse - because Step 1 already confirmed the PR is merged, use
   `git branch -D <headRefName>` in that case. Never force-delete a branch whose PR
   you have not confirmed merged.
5. **Prune stale refs.** `git fetch --prune` to drop remote-tracking refs for branches
   GitHub deleted on merge.
6. **Report** what changed: base updated, worktree removed (if any), branch deleted,
   refs pruned. If other local branches exist whose PRs are *also* merged, list them
   and offer to clean those too - but only after confirming each one is merged.

"Clean up any local branches" means the **merged** ones. Only ever delete a branch
whose PR is confirmed merged; leave branches with unmerged work alone.
