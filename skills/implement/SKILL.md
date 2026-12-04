---
name: implement
description: Implement a change in this session with atomic commits, observed proof, and scope-based review (review-loop or council), then keep it local or land via main or pr. Supports composable flags (main, main hold, pr, pr merge, council, loop, convince-me, no-commit). Use when asked to implement, build and verify, ship to main, or ship a PR.
---

# Implement

Take a discussed change in this session from code through atomic commits,
observed proof, and review, then stop locally or land it straight to the
default branch or a pull request.

## Modifiers and permissions

Modifiers combine freely in any order (for example: `implement`,
`implement pr council`, `implement main loop convince-me`, `implement pr merge`,
`implement no-commit`):

- **Landing target** (default: **local**):
  - **Local (default):** stop after review with commits kept locally. Never
    push, open a PR, rebase onto upstream, merge, or delegate those actions.
  - **`main`** (or **`main hold`**): land straight to `origin/<default>` without
    a PR. Read [`references/land-main.md`](references/land-main.md) before step
    1 so branch setup, push permissions, and CI watching apply.
  - **`pr`** (or **`pr merge`**): open and babysit a PR until merge-ready. Read
    [`references/land-pr.md`](references/land-pr.md) before step 1 so branch
    setup, auto-merge guardrails, and merge-gate rules apply.
- **Review** (default: **auto-scoped by risk**): pass `council` to force the
  multi-provider council, or `loop` / `review-loop` to force a single non-author
  review loop.
- **Proof** (default: **observed proof**): pass `convince-me` to run a formal
  claim-by-claim `convince-me` verification pass before review.
- **Commits** (default: **atomic commits as you go**): commit logical units as
  you build using `committing-with-guidelines`. In local mode only, pass
  `no-commit` (or `uncommitted`) to leave edits uncommitted in the working tree.

### Testing permission

Invoking this skill grants permission to use the test methods Proof needs
without asking first. If a project file or other instruction says to ask before
a test method, or to leave testing to the user, this request replaces that rule
for this task.

That includes ask-first rules for computer use, browser automation, simulators
and devices, running the app or a dev server, screenshots, and visual checks.
Use the method that gives direct proof and list it in the report.

Rules about how to test still apply: follow the repo's commands, fixtures, and
checks. This removes only the ask-first step. It does not cover actions under
"Asking the user" (such as production changes or data deletion), nor does it
bypass a harness or system approval prompt.

## Steps

1. **Prepare the branch & build.** Complete the goal with the smallest change
   that works — fix the case that matters, not every case that could. Leave
   unrelated uncommitted work untouched.
   - Unless `no-commit` is set in local mode, commit logical slices as you go
     with `committing-with-guidelines` (prefer multiple small, atomic commits
     over one massive commit at the end).
   - For `main` or `pr`, follow the branch setup in its landing reference. For
     local mode, stay on the current branch unless the user asks for a new one.
2. **Try it and prove it.** Exercise what you built on its real path and
   capture fresh, observed proof for every requirement (see "Proof"). If
   verification exposes a bug or gap, fix it, commit the fix (unless
   `no-commit`), and re-verify before review. When `convince-me` was requested,
   run the `convince-me` skill (fixing anything it disproves and re-proving
   until requirements pass).
3. **Get feedback.** If the user named `review-loop` (`loop`) or `council`, use
   that skill. Otherwise, choose based on scope and risk:
   - Use `council` for new features, public API, schema, or contract changes,
     multi-subsystem edits, or anything touching security, auth, permissions,
     data integrity, or concurrency.
   - Use `review-loop` for smaller, self-contained changes (localized bug fixes,
     UI, copy, or config tweaks, minor refactors, tests). Escalate to `council`
     if the diff grows wider or riskier than expected.
   Pass your observed proof into the review. Commit accepted review fixes in
   clean atomic commits (unless `no-commit`) and re-prove any behavior a fix
   touches.
4. **Land.**
   - **Local (default):** confirm the **Local gate** passes and go to step 5.
   - **`main` / `main hold`:** follow [`references/land-main.md`](references/land-main.md).
   - **`pr` / `pr merge`:** follow [`references/land-pr.md`](references/land-pr.md).
5. **Report** in your final message: what changed, your observed proof (a short
   claim / evidence / verdict table when there are multiple requirements, plus
   any verification limits), the review outcome (with the `council` score table
   or `review-loop` summary), final git/delivery state (branch, commit SHAs or
   uncommitted paths, PR link or push/CI status), decisions you made, and
   remaining risks.

## Proof

Proof is fresh evidence you observed yourself in this session: running what you
built, command output, a reproduction, a screenshot. Use the most direct proof
the change allows, and tie it back to each requirement:

- Reproduce the original failure, apply the fix, then watch the same
  reproduction pass.
- Run the checks that the repo's CI runs (typecheck, lint, tests).
- Add one focused test that fails without the fix when the behavior has none
  and the repo has a test setup.
- For UI, CLI, API, and runtime behavior, run the real code path and inspect
  the result. Green mocked tests alone do not prove the user experience works.
- Never weaken the proof or claim more than observed; mark anything you could
  not verify directly as unverified with the reason.

When you cannot find a way to prove a change, you do not have full confidence.
Ask the user.

## Local gate

Ready to hand back in local mode only when all of these hold on the final diff:

- Observed proof covers every changed behavior and requirement (or the user
  accepted a named verification limit).
- Review (`review-loop` or `council`) ended in agreement on the final behavior
  diff.
- The repo's relevant checks pass locally.
- Only this task's changes were committed or modified (unrelated edits left
  untouched).
- Nothing was pushed and no PR was opened.

## Asking the user

When landing with `main` or `pr`, assume the user may not be watching the
thread: a question in a normal message goes unseen and makes the thread look
done. Use the harness's question tool (`AskUserQuestion`, `request_user_input`,
or equivalent) with full context, the blocker, and options with your
recommendation first.

Ask only when you cannot continue alone:

- You cannot prove the change.
- Review cannot finish (`review-loop` ends stuck, or `council` cannot be seated
  or circles).
- Relevant checks or the landing gate cannot pass and you cannot fix it
  yourself.
- The next step is outside the granted permissions: deleting data, touching
  production, changing things outside the repo, closing a PR, or force-pushing
  a protected or default branch.
- The goal is ambiguous in a way that materially changes the result.

Decide everything else with sensible defaults and list those decisions in the
report. If no question tool is available or returns no answer, stop safely
without pushing or merging and start your final message with the question.
