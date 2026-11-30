# Land to Default Branch (`implement main` / `implement main hold`)

The user invoked `main` because they may not be watching this thread and want
the work shipped straight to origin's default branch without a PR. Stay active
until the final report; ending your turn while CI is pending stops the work.

## Mode and permissions

- **Default (`implement main`):** push this task's commits to
  `origin/<default>` as a fast-forward and watch CI on the pushed commit.
- **With `hold` (`implement main hold`):** stop after rebasing with commits
  ready locally. Never push to the default branch or any other branch, open a
  PR, or delegate those actions. Hand back the exact push command.

Grant: pushing this task's commits to `origin/<default>` as a fast-forward
(unless `hold` was passed). Never force-push the default branch, rewrite
commits already on origin, or bypass branch protection.

## Before step 1 (branch setup)

1. **Find the default branch.** Fetch origin and read its default branch
   (`git symbolic-ref refs/remotes/origin/HEAD`, or
   `gh repo view --json defaultBranchRef`). It may be `main`, `master`, or
   something else.
2. **Choose where to commit.** Work on the local default branch, or on a branch
   when the checkout holds unrelated work, you are in a worktree, or a branch
   keeps things cleaner.

## Landing steps (step 4)

1. **Ensure all task changes are committed** cleanly with
   `committing-with-guidelines`. Leave unrelated uncommitted work where you
   found it.
2. **Rebase** onto the latest `origin/<default>`. If upstream moved, re-run the
   repo's CI checks on the rebased commits, and re-prove any behavior a
   conflict fix touched.
3. **Push or hold.**
   - **With `hold`:** fetch origin once more and rebase if `origin/<default>`
     moved, confirm the **Push gate** passes, leave commits on the local
     branch, and skip step 4.
   - **Default:** push when the **Push gate** passes with
     `git push origin HEAD:<default>`. If rejected as non-fast-forward, return
     to step 2 and push again.
4. **Check CI.** If the repo runs CI on pushes to the default branch, wait for
   the run on your commit (`gh run watch <id> --exit-status`). When your change
   breaks it, fix forward with a new atomic commit, prove, review, rebase, and
   push again.

## Push gate

Ready to push only when all of these are true on the rebased commits:

- Observed proof covers every change in `git diff origin/<default>..HEAD`.
- Review (`review-loop` or `council`) ended in agreement.
- The repo's CI checks pass locally.
- The commits hold only this task's changes.
- The push is a fast-forward of `origin/<default>`.

Pushed history is shared: fix it forward with new commits. If origin rejects
direct pushes (protected branch, required PR), ask the user and offer
`implement pr` as the recommended option.

## Report additions

Include in your final report: the default branch, each commit SHA, whether
commits were pushed or held (with `git push origin HEAD:<default>` and the
holding branch when held), and the CI result.
