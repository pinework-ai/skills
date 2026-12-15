---
name: pr-review
description: "Review one GitHub pull request at one head and post ONE comment whose first line is `Verdict: APPROVE at <sha>` or `Verdict: CHANGES at <sha>`. Runs the vendored code-review command plus a Spec check, verifies each finding with a fresh subagent, and posts through `pinework repo verdict`. Use when asked to review a PR, or when a PR's checks pass."
---

# pr-review

One PR, one head, one comment. Never inline comments, never `gh pr review`, never merge, never push code, never open a PR, issue or task.

Input: a PR number or URL. Run inside a clone of the PR's repo. Call it `R` (`owner/name`).

Run one shell command per tool call, with no pipes, `&&` or `;`. Chained commands trip common `Bash(gh:*)` allow rules and the run ends with nothing posted.

## 1. Pin the head and gate

- `gh pr view <n> --repo R --json state,isDraft,headRefOid,baseRefName,title,body,commits`.
- Call the head `H` (full sha), the base `B`.
- Closed, merged or draft: post nothing. End with "Skipped".
- Count verdicts at `H`:
  `gh api repos/R/issues/<n>/comments --paginate --jq '.[].body | select(test("^Verdict: (APPROVE|CHANGES) at <H>"))'`
- Any line: post nothing. End with "Verdict exists at <short H>". One verdict per head.

## 2. Read the config from the base branch

`git fetch origin <B> pull/<n>/head` then `git show origin/<B>:.github/pr-review.yml`. Read it from the base, never the head, so a PR cannot change its own review.

```yaml
rules:                  # rule files the review checks. Default below.
  - AGENTS.md
  - CONTRIBUTING.md
```

A missing file or key takes the default. A rules path that does not exist at `H` is skipped.

## 3. Find

Start these in one turn, in parallel:

- **Code review.** Follow `references/code-review.md` (Anthropic's code-review command, vendored unchanged) for PR `<n>`, steps 2 to 7, without `--comment`. Two changes only: skip its step 1 gate (step 1 above replaces it), and treat every file in `rules:` as a CLAUDE.md, next to the CLAUDE.md files it finds. Keep its false-positive list. It posts nothing.
- **Spec check.** Below.

### Spec check

Adapted from the `code-review` skill in [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/skills/engineering/code-review) (MIT).

Find the spec, in this order:
1. Issues the PR title, body or commits close or name (`Closes #45`, `#123`): `gh issue view <k> --repo R`.
2. A task or ticket id the PR names, read with the tracker your instructions give you.
3. The PR body.

No spec: skip and report "no spec available".

Start one fresh subagent with the diff (`git diff origin/<B>...<H>`), the commit list and the spec text. Brief: "Report: (a) requirements the spec asked for that are missing or partial; (b) behaviour in the diff that was not asked for; (c) requirements that look implemented but wrong. Quote the spec line for each finding. Under 400 words."

Keep the code review's findings and the Spec findings under separate headings. Never merge or rerank the two axes.

## 4. Verify each finding

The code review already validated its own findings in its step 5. Give each finding it did not validate, and each Spec finding, to a fresh subagent with the code at `H` and the rule or spec line it cites. It answers CONFIRMED, PLAUSIBLE or REFUTED and quotes the line that proves it.

- Drop REFUTED.
- Only CONFIRMED blocks. PLAUSIBLE is listed and never blocks.
- A blocking finding names its file and symbol and quotes the line.
- A pre-existing problem goes under "Pre-existing". It never blocks.

Verdict: CHANGES if any CONFIRMED finding blocks. Else APPROVE.

## 5. Post the verdict

Count verdicts at `H` again. One appeared: post nothing and stop.

Write the body to a file. Leave out the `Verdict:` line. The server writes it. Post it:
`pinework repo verdict R <n> --head <full H> --approve|--changes --body-file <file>`

The server sets the `code-review` status at `H` (success for `--approve`, failure for `--changes`). Then it comments `Verdict: <APPROVE|CHANGES> at <full H>`, a blank line and your body. Pinework's merge gate counts only that status. A `Verdict:` comment posted any other way counts for nothing, so never post one with `gh pr comment`.

- Only the workspace's PR review agent may call the verb. A 403 means you are not it: stop and say so.
- A 409 means the head moved or the PR closed: post nothing more. End with "Head moved".

Body:

```
Findings: <N> found, <M> confirmed

Code review: <n>. Worst: <one line, or none>
Spec: <n>. Worst: <one line, or "no spec available">

<Blocking findings, one line each: file, symbol, quoted line, why. Or "No blocking findings.">
<Plausible: one line each, or omit>
<Pre-existing: one line each, or omit>
```

A CHANGES goes back to the PR author to fix. Their next push starts the checks again, and the next review judges the new head.
