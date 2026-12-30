# PR description template

If the repository has its own PR template (`.github/pull_request_template.md` or
similar), use that one instead.

Goal: a reviewer sees the important points in under two minutes. One line per
point. TL;DR, Scope, Review focus and Links are always there; a PR with few changes
may drop Judgment calls, Rollout & risk or Manual testing; add no other sections.
No history ("first we tried..."), no repeats of the TL;DR, no done-check tables
(they stay in the spec). No real personal or customer data, and no names of people
who reported or tested something. The `<!-- -->` notes are rules: follow them and
delete them.

```markdown
## TL;DR

<!-- What and why, not how. The reader must understand the PR from this section
alone. At most three bullets. -->
- **<Short lead>:** what changes for the user or the system, and why. Explain a
  domain abbreviation once.

## Scope

- **In:** the areas this PR touches (paths or packages). Say which shared code is
  not touched, or only regenerated.
- **Out:** what is deliberately not in this PR, each with its follow-up ticket or
  the word "undecided".
- **Lane:** <!-- lite lane only --> "Lite lane: <why>; <N> changed lines without
  tests and generated files", and say so if that is past the lite criteria.

## Judgment calls

<!-- Only real choices between reasonable options, not a changelog and not every
decision from the spec. -->
- The choice made, and why in a few words.

## Rollout & risk

<!-- Everything the person who merges must know before the merge. -->
- Feature switches and their default.
- Deploy or merge order, overlaps with other open PRs, reviews or approvals still
  needed from other teams.
- "After the merge: ..." for checks that can only run after the merge or deploy.

## Review focus

<!-- 3-6 lines, highest risk first. Bold only the statement of what must hold, or
nothing stands out. Name every test file. Link files to their diff in the PR's
"Files changed" view (https://github.com/<owner>/<repo>/pull/<N>/files#diff-<sha256
of the path>): it stays valid after the branch is deleted; a branch link breaks. -->
- **<What must hold, a few words>**: the cases covered. [`<file>`](<diff link>)
  <br>↳ tested in [`<test file>`](<diff link>)

## Manual testing

<!-- Only checks that can run before the merge; drop the section when there are
none. Never hide a known gap: list it unticked. -->
- [x] **<Check that was done>** (when, where): one-line result.
- [ ] **<Check still open>**: what must happen and where to look.
- **For reviewers:** what a reviewer can safely try, and what needs special access.

## Links

<!-- If there is a ticket, link it in its ticket system. Link the spec and plan if
they exist. Then the repository's tracker reference line, if it uses one. -->
<ticket link> · <spec> · <plan>
```
