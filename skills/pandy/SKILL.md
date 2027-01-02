---
name: pandy
description: >-
  Andy's PR descriptions: write or update a PR body from the real diff, with
  the intent, whether the change is a one-way or two-way door, its risk, and
  evidence that matches that risk. Use when the user invokes "pandy" or /pandy,
  or when dandy or afk opens a PR. Never merges.
---

# pandy

Write a PR description that lets Andy judge the change without reading every line: what it's for, how hard it is to undo, where it could hurt, and what proves it works.

pandy owns the PR body. Code taste belongs to `tandy`, CI and review bots to `babysit-pr`, and merging to Andy.

## Steps

1. **Read the change.** Find the base branch (the PR's base if one exists, otherwise the repo's default branch), fetch it, and read the full diff and commits against it. Read the linked issue, plan or decisions if there are any. Describe what the diff does, not what the task said it would do.
2. **Classify it:** the door and the risk, each with its reason (see below).
3. **Check the evidence** against the risk. If something is missing, run it when you can do so safely; otherwise list it as not run.
4. **Write the body** in the format below.
5. **Open or update the PR:**
   - **No PR yet:** if the working tree has uncommitted changes, stop and ask (under `afk`, commit the task's own changes and leave the rest). Push the branch and open the PR. Never push to the default branch; if you're on it, create a branch first.
   - **PR exists:** read its current body first. Update what the diff made stale, and keep anything a person or bot added, including images and issue links.

   In T3, create the PR with `pull_request_create`, or link it with `link_pull_request` if it was created another way.

Share the PR link with its door and risk in one line.

## Door

How hard is this to undo once it's merged and in use? Judge the effect, not the git revert.

- **Two-way:** reverting the code puts everything back. Copy, layout, internal refactors, anything behind a flag that's off by default.
- **One-way:** reverting the code isn't enough. Deleted or reformatted data, a public API or event others now depend on, messages sent, money moved.

A flag makes a change two-way only if turning it off really restores the old behavior. A migration that runs regardless of the flag is still one-way.

If part of the change is one-way, the whole PR is one-way.

## Risk

How likely is this to break something, and how bad would it be? This is separate from the door: an auth bug is easy to revert and still high risk.

- **Low:** uses existing pieces as they are, or changes something isolated.
- **Medium:** changes existing behavior, or extends a module or contract other code relies on.
- **High:** adds a new core building block or data model, or a mistake would lose data, leak access or cost money.

Hard rules, whatever the diff size:

- Changes to auth, permissions, money, database schema, stored data or a public contract are **never low**.
- A one-way door that touches stored data or money is **always high**.
- Between two levels, pick the higher one.

Give the reason in terms of this diff ("changes how every webhook is verified"), never "small change".

## Evidence

Match the proof to the risk and the kind of change:

| Change | Expected evidence |
|---|---|
| Low | The repo's checks. Before/after when it's visible |
| Medium | The above, plus tests or a real run of the changed behavior |
| High | The above, plus a review by a separate agent or person |
| One-way door | The above, plus a check against realistic data, and Andy's explicit approval before merging |

- Report only what was actually run on this diff, and what it showed.
- Always say what wasn't run or couldn't be proven. A gap stated plainly is fine; a hidden one isn't.
- Use captured evidence (real screenshots, output, requests), never a made-up example.

## Format

Always include:

```markdown
## Intent
<the outcome this is for and why it's needed, in one to three sentences>

**Door:** <two-way | one-way>: <reason>
**Risk:** <low | medium | high>: <reason>

## Changes
- <what changed, in short bullets>

## Verification
- <what ran and what it showed>
- Not run: <what, and why>
```

Add a section only when it applies:

- **Before merging:** required for a one-way door, placed right after Risk. What can't be undone, the rollback or recovery plan, and whether a flag or a split could make it two-way.
- **System changes:** for medium and high risk. One row per module, table or contract touched: its name, whether it's added, extended, composed (used as is) or deleted, and the effect. Add one small Mermaid sequence diagram when the flow between parts changed.
- **Before / after:** for visible changes, when you can upload images.
- **Cleanup:** old code, flags or data to remove later, and the condition for removing it. Link the issue if there is one; don't create one unasked.
- **Decisions:** calls Andy hasn't seen yet, with the alternative not taken.

Link issues at the end: `Closes` only when the PR fully resolves it, `Refs` otherwise.

Keep it short, as `tandy` asks. A typo fix needs about five lines of content. Don't walk through files, repeat the diff, or leave empty sections.

**If the repo has a PR template,** fill that in instead, and add only the Door and Risk lines, plus **Before merging** for a one-way door.

Never include secrets, credentials, customer data or internal working files.
