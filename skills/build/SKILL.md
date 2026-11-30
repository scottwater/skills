---
name: build
description: Implement a discussed change locally through observed proof and review (review-loop or council by scope), stopping without pushing or opening a PR. Pass commit to create local commits. Use when asked to build and verify a change locally, or to go build this and leave it.
---

# Build

Take a discussed change from idea to verified, reviewed local code in the
current session, then hand it back without pushing or opening a PR.

## Mode and permissions

- **Default (leave locally, uncommitted):** finish the change, prove it works,
  run review, and stop with the edits in the local working tree. Never commit,
  push, open a PR, rebase onto upstream, merge, or delegate those actions.
- **With `commit`:** after review agrees and checks pass, commit only this
  task's changes locally with `committing-with-guidelines`. Still never push,
  open a PR, rebase onto upstream, or merge.

Invoking this skill grants permission to use the test methods Proof needs
without asking first.

## Testing permission

Invoking this skill is the permission. If a project file or other instruction
says to ask before a test method, or to leave testing to the user, this request
replaces that rule for this task.

That includes ask-first rules for computer use, browser automation, simulators
and devices, running the app or a dev server, screenshots, and visual checks.
Use the method that gives direct proof and list it in the report.

Rules about how to test still apply: follow the repo's commands, fixtures, and
checks. This removes only the ask-first step. It does not cover actions under
"Asking the user" (such as production changes or data deletion), nor does it
bypass a harness or system approval prompt.

## Steps

1. **Build the change.** Complete the goal from the discussion with the
   smallest change that works. Fix the case that matters, not every case that
   could. Stay on the current branch unless the user asked for a new branch,
   and leave unrelated uncommitted work untouched.
2. **Try it and prove it.** Exercise what you built on its real path and
   capture fresh, observed proof for every requirement (see "Proof"). If
   verification exposes a bug or gap, fix it and re-verify before review. If
   the user asks for a formal `convince-me` pass, run `convince-me` (fixing
   anything it disproves and re-proving until requirements pass).
3. **Get feedback.** If the user named `review-loop` or `council`, use that
   skill. Otherwise, choose based on scope and risk:
   - Use `council` for new features, public API, schema, or contract changes,
     multi-subsystem edits, or anything touching security, auth, permissions,
     data integrity, or concurrency.
   - Use `review-loop` for smaller, self-contained changes (localized bug fixes,
     UI, copy, or config tweaks, minor refactors, tests). Escalate to `council`
     if the diff grows wider or riskier than expected.
   Pass your observed proof into the review, and re-prove any behavior a fix
   touches.
4. **Commit if requested.** Only when the user passed `commit`, commit this
   task's changes with `committing-with-guidelines` after review agrees and
   checks pass. Leave unrelated uncommitted work where you found it.
5. **Report** in your final message: what changed, your observed proof (a short
   claim / evidence / verdict table when there are multiple requirements, plus
   any verification limits), the review outcome (with the `council` score table
   or `review-loop` summary), local git state (uncommitted paths or commit
   SHAs, confirming nothing was pushed and no PR was opened), decisions you
   made, and remaining risks.

## Proof

Proof is fresh evidence you observed yourself in this session: running what you
built, command output, a reproduction, a screenshot. Use the most direct proof
the change allows, and tie it back to each requirement from the discussion so
the user can verify the case is honest:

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

## Ready gate

Ready to hand back only when all of these are true on the final diff:

- Observed proof covers every changed behavior and requirement (or the user
  accepted a named verification limit).
- Review (`review-loop` or `council`) ended in agreement on the final behavior
  diff.
- The repo's relevant checks pass locally.
- Only this task's changes were modified or committed (unrelated edits left
  untouched).
- Nothing was pushed and no PR was opened.

## Asking the user

Ask only when you cannot continue alone (using the harness's question tool when
available, with full context, the blocker, and options with your recommendation
first):

- You cannot prove the change.
- Review cannot finish (`review-loop` ends stuck, or `council` cannot be seated
  or circles).
- Relevant checks fail and you cannot fix them yourself.
- The next step is outside the grant above: deleting data, touching production,
  or changing things outside the repo.
- The goal is ambiguous in a way that materially changes the result.

Decide everything else with sensible defaults and list those decisions in the
report.
