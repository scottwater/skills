# Land via Pull Request (`implement pr` / `implement pr merge`)

The user invoked `pr` because they may not be watching this thread and want the
work taken end-to-end into a merge-ready pull request. Stay active through
`babysit-pr` until the final report; ending your turn while checks are pending
stops the work. Always call `unwatch_pull_request` in T3 Code before stopping
unmerged or asking a question.

## Mode and permissions

- **Default (`implement pr`):** stop with the PR open, merge-ready, and
  unmerged. Never merge, enable auto-merge, enter a merge queue, push to the
  default branch, bypass branch protection, or delegate those actions. Disable
  any existing auto-merge and remove the PR from any merge queue before work
  begins and again before each push; report those changes. If you cannot
  prevent automatic merging, report the blocker before proceeding.
- **With `merge` (`implement pr merge`):** you are authorized to merge the PR
  once the **Merge gate** passes.

Grants:
- Force-push the PR's own branch with `--force-with-lease` after a rebase.
- Merge the PR only when `merge` was requested.

## Before step 1 (branch setup)

If you are on the default branch, create a descriptive branch first. If a PR
already exists for the current branch and `merge` was not requested, disable
any existing auto-merge and remove it from any merge queue before starting.

## Landing steps (step 4)

1. **Ensure all task changes are committed** cleanly with
   `committing-with-guidelines`, and rebase onto the latest default branch. If
   rebase conflicts touch behavior, re-run checks and re-prove the affected
   behavior.
2. **File the PR** with the `file-pr` skill. Add one short line to the
   description saying how you proved the change, and the council's score table
   when `council` reviewed it. Attach screenshots when helpful and uploadable.
3. **Babysit the PR** with the `babysit-pr` skill. Fix CI failures and real
   human review findings with atomic commits; prove each fix before pushing it.
4. **Finish at the merge gate.**
   - **Default (no `merge`):** use the **Merge gate** as the readiness check.
     Fetch the target branch and check the live PR's head, base, checks,
     reviews, and mergeability. Confirm it is open, not a draft, and not set to
     auto-merge (if someone else merged it, report that). Call
     `unwatch_pull_request` in T3 Code before handing off with a verdict:
     **Ready to merge**, **Waiting for required approval**, or **Blocked**.
   - **With `merge`:** merge when the **Merge gate** passes, using the repo's
     allowed merge method and branch protection (never `--admin`). If the repo
     uses a merge queue or auto-merge, stay active until GitHub reports the PR
     as merged.

## Merge gate

Full confidence means all of these are true on the latest commit:

- Observed proof and review cover the final diff (re-check behavior changes and
  meaningful conflict fixes).
- Required checks are green.
- Every review comment is fixed or answered with a written reason, and no
  review thread is unresolved.
- No human review still requests changes.
- The branch is up to date with the default branch, and GitHub reports it as
  mergeable.

Ask the user if another PR makes this one obsolete, or if the merge gate cannot
pass and you cannot fix it yourself.

## Report additions

Include in your final report: the PR link, final head or merge commit, and the
verdict (open and unmerged, or merged).
