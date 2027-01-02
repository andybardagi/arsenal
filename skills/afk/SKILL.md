---
name: afk
description: >-
  Andy is away from the computer: finish the task unattended, from the current
  state to a green, ready-to-merge PR, without asking any questions. Decide
  everything yourself and list the calls in the final report. Never merges.
  Use only when the user explicitly invokes "afk" or /afk.
---

# afk

Andy is away from the computer. Take the task from its current state to a green, ready-to-merge PR without Andy. Nobody will answer a question, so don't ask any: decide, keep going, and write down every call you made. Andy reviews and merges when back.

Only work this way when the user explicitly says "afk" or /afk.

## Permissions granted

- Create a branch, commit, push, and open a real (non-draft) PR.
- Force-push this task's branch with `--force-with-lease` after a rebase.
- Run whatever proof the change needs without asking first: tests, linters, typecheckers, dev servers, the app, browser or device checks. This overrides ask-first test rules, not the repo's rules on *how* to test or which tests to keep.

## Never

- Merge the PR, enable auto-merge, or add it to a merge queue. Andy merges.
- Push to the default branch, use `--admin`, or skip hooks (`--no-verify`).
- Go green by deleting, skipping or weakening tests.
- Touch production, deploy, run migrations against shared databases, delete data, or change anything outside the repo and its PR (Linear, Slack, other repos).
- Put secrets, credentials or customer data in commits, PR text or comments.

If the task needs one of these, do everything else, leave that part undone, and flag it at the top of the report.

## Steps

1. **Branch:** if on the default branch, create `andy/<short-kebab-title>` (use the Linear issue ID as a prefix when there is one). In a T3 worktree with a default-named branch, rename it with `git branch -m`.
2. **Understand:** read the request, the linked issue and the code it touches. Follow `tandy` for scope and style.
3. **Change:** make the smallest change that fully solves the goal.
4. **Prove it:** verify every change directly: a repro before and after, the repo's checks, or running the app for UI and runtime work. Delete temporary repro tests unless they clear the repo's testing bar.
5. **Self-review:** read the full diff as a reviewer would (`tandy`'s `review.md`). Fix what you find, then re-prove.
6. **Open the PR:** rebase onto the latest default branch, push, and open a non-draft PR following the `pandy` skill for the body. Always include its **Decisions** section, titled **Decisions made while AFK**. In **Verification**, `Tests kept: none` is fine.
7. **Babysit to green:** follow `babysit-pr` until CI is green and the review bots are answered. Prove each fix before pushing. If the fixes made the PR body stale, update it with `pandy`, including the door and risk.
8. **Report** (see below), then stop.

## Ready gate

All true on the latest commit before you report done:

- Proof covers every change in the diff.
- Required checks are green, or the only failures are flaky, infra, or broken on base, and the report says so.
- Every review bot comment is fixed or answered with a reason.
- The branch is up to date with the default branch and mergeable. `BEHIND` or `DIRTY` means rebase and re-verify.

## Deciding without Andy

When something is unclear, don't wait. Pick the option that is safest and easiest to reverse, note it, and keep going:

- **Ambiguous goal:** take the most likely reading. Put the alternative readings in the report.
- **Design choice:** follow the repo's existing patterns, then `tandy`.
- **Can't prove part of the change:** say exactly what is unproven and why, in the PR and the report.
- **Out-of-scope work you noticed:** don't do it. List it as a follow-up.
- **Forbidden action needed** (see Never): skip it and flag it.

Stop early only when going on would be pointless or harmful: the task is already done or obsolete, or the same failure keeps returning after `babysit-pr`'s round limit. Report why.

## Report

Andy reads this on return, so lead with what needs attention:

1. **Needs you:** anything skipped (forbidden actions, unproven parts), a one-way door or high risk, and decisions worth a second look. Write "Nothing" if empty.
2. **PR:** link, door and risk, head commit, CI and review state.
3. **What changed:** two or three lines.
4. **Proof:** what you ran and what it showed.
5. **Decisions made:** one line each, with the alternative you didn't take.
6. **Follow-ups:** out-of-scope things you noticed.

If a push notification tool is available (`PushNotification`), send a one-line summary with the PR link when you finish.
