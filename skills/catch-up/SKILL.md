---
name: catch-up
description: Give a brief, read-only status and next step when the user says "catch up", "catch me up", or "where did we leave off?" about a coding thread, branch, PR, or issue.
---

# Catch Up

Help the user decide whether to pick this work back up. A catch-up alone
leaves the checkout, PRs, issues, processes, watches, and thread state alone.
Use earlier plans and handoffs only as evidence.

## Protect pinned threads

In T3 Code, match the target's `threadId` in `t3_thread_list` (use
`currentThreadId` for this thread). Scope to its `projectId` or use
`allProjects: true` if unknown. Pass `nextCursor` as `cursor` until found or
exhausted. Only a matching entry with `pinned: false` is unprotected.

Never automatically drop, close, settle, archive, or unpin a protected thread,
even during bulk cleanup. Only a direct request for that specific thread
and action can override this protection.

## Recover the goal

Start with the named target or the current conversation. Find the last agreed
goal, decisions, and stopping point. In T3 Code, use `t3_thread_read` for a
referenced thread. Follow linked worker or review results only when they
affect what's left. If two targets still fit, ask which one.

## Check what changed

- Match the worktree, branch, and commits to the goal. Inspect relevant staged,
  unstaged, untracked, and unpushed work. A shared checkout may contain other
  agents' edits. Keep unrelated changes out of the recap.
- For a PR, check live state, actual base and head, checks, and unresolved
  reviews. For a linked GitHub or ToVo issue, read current status and blockers
  without claiming or updating it. A ToVo issue can be completed at PR creation.
- Check whether the goal is already met on the current target branch. Use the
  PR's base for fit and the default branch to verify what landed. Verify local
  refs against the remote or read the files remotely. Look for a replacement
  when the affected behavior moved or another PR covers it.
- Compare earlier test results, worker proof, and review findings with the
  current changes. Flag stale or unavailable evidence where it affects the
  recommendation. If access is missing, give the best supported recap.

## Give a 15-second recap

Lead with one recommendation and the decisive fact.

- **Continue** when the goal still matters and the approach fits. If uncertain,
  make the missing check the next step.
- **Rework** when the goal survives but the approach no longer fits. Name the
  smallest change that would work now.
- **Drop** when the goal is demonstrably met, superseded, or obsolete. For a
  protected thread, always say **Keep open** and give the reason the work ended.
  Check for remaining local work first. A closed PR or competing open PR alone
  is weak evidence.

In plain English, give the goal, where it stands, up to three blockers, and
one concrete next step (or “nothing left”). Link the relevant evidence. Skip
the chronology. Stop here unless the user also asked for action.

## Follow through when asked

Use `modernize` for an explicit PR update and `babysit-pr` for requested
monitoring. A recommendation alone starts neither.

For requested cleanup, act only on confirmed task-owned items. Close only
the PRs or issues the user authorized. Keep shared issues open for a successor
PR. Use `leaving-pr-comments` for requested comments. Verify recorded handles
before stopping resources and preserve dirty files. Report anything skipped
or blocked. For requested T3 thread changes, recheck pin status immediately
before calling `t3_thread_organize`. Settle last, after the requested work
succeeds.
