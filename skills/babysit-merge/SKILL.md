---
name: babysit-merge
description: Wait for human approval, update, validate, and squash-merge a same-repository pull request, including the first unmerged member of a native GitHub stack.
---

# Babysit merge

Finish a pull request from a checked-out branch that tracks the pull request's head branch. The
pull request may already have human approval or may still be waiting for it. The local branch name
may differ from the remote head branch, including in app-managed worktrees. Wait for approval when
needed, update the branch with the target branch, wait for required validation, and squash-merge it
only while every gate below remains satisfied and no outstanding discussion would reasonably
benefit from another commit or a human decision.

This workflow supports same-repository pull requests only. Do not use it for fork pull requests.
Do not rebase, force-push, enable auto-merge, or bypass branch protection. Do not run commands to
delete local or remote branches.

## Establish the deadline

At the start, record the current UTC time and a hard deadline exactly eight hours later. The
deadline is wall-clock time, not accumulated wait time. Before every wait, retry, remote update,
local update, push, or merge attempt, compare the current time with the deadline. If the deadline
has been reached, stop without starting that operation and report the timeout outcome.

Do not reset or extend the deadline after a push, CI restart, target-branch advance, conflict, or
merge race.

## Wait in the foreground

Use short, bounded foreground polling cycles for every approval, CI, GitHub-state, and asynchronous
merge wait. A helper command's poll count, timeout, or observation window is never the workflow
deadline and must not end the workflow while the original eight-hour deadline remains.

- Run one polling cycle per synchronous tool call: check the deadline, read the complete fresh
  state required by that wait, apply the relevant judgment, then sleep for at most 20 seconds.
- Keep each command comfortably shorter than the tool's synchronous wait limit. Never launch a
  background or detached wait, and never allow a long synchronous command to spill into the
  background.
- If a wait command unexpectedly continues in the background, stop that command and resume with
  short foreground cycles. Do not return control to the user merely because a helper window ended.
- Do not send a final response while approval, CI, target incorporation, or merge confirmation is
  still pending and the original deadline has not expired.

## Preflight

Perform every preflight check before changing local or remote state:

1. Require `gh auth status` to succeed for the repository host.
2. Require a completely clean worktree, including tracked, staged, and untracked files.
3. Resolve the current local branch, current repository, `origin` repository, configured upstream,
   local `HEAD`, and upstream remote-tracking head. Require the upstream remote to be `origin`, and
   derive the remote head branch from that upstream. Fetch `origin` before comparing commit IDs.
4. List open pull requests for the upstream remote head branch in the current repository. Require
   exactly one, and require it to be non-draft.
5. Read the pull request's base repository, head repository, base branch, head branch, head commit,
   state, and draft status. Require all of the following:
   - the PR is open and non-draft
   - the base and head repositories are the current repository
   - the PR is not cross-repository
   - `origin` identifies that same repository
   - the PR head branch is the upstream remote head branch
6. Require the authenticated user to have push access to the repository. Repository permissions
   of `WRITE`, `MAINTAIN`, or `ADMIN` qualify; do not assume merge permission merely from
   authentication.
7. Require the branch's configured upstream to be exactly `origin/<PR-head-branch>`. The local
   branch name does not need to match. Require local `HEAD`, that remote-tracking ref after fetch,
   and the PR head commit to be the same commit.
8. Read the complete, paginated review history. Exclude reviews whose author is a bot, including
   GitHub users with type `Bot` and bot-style application logins. Ignore dismissed reviews. For
   each remaining human reviewer, select that reviewer's latest non-dismissed review by submission
   time, using review ID as a deterministic tiebreaker.
9. Record whether at least one selected latest human review is an explicitly submitted `APPROVED`
   review. Branch protection, `reviewDecision`, mergeability, labels, bot reviews, and passing
   checks do not substitute for this human approval. If any selected latest human review is
   `CHANGES_REQUESTED`, treat it as blocking and stop. `COMMENTED` and `PENDING` neither approve
   nor block. A missing approval is a waitable state, not a failed preflight.
10. Read the complete, paginated PR conversation and every review thread, including all comments,
    authors, timestamps, paths, positions, outdated status, and resolution status. Apply the
    outstanding-question judgment below. Do not proceed if it finds a blocking or ambiguous item.
11. Check native stack membership. For a stack member, apply the scope checks below.

Use complete API pagination for reviews, review threads, review comments, and conversation
comments; summary fields alone are not sufficient. Do not mutate the branch if any preflight
requirement fails. When every requirement passes except human approval, enter the approval wait
without changing local or remote state.

### Native stack scope

Use the [Stacks API](https://docs.github.com/en/pull-requests/reference/stacked-pull-requests-apis-and-webhooks) to read membership and the ordered stack detail. Record the stack number, target branch, and ordered PR numbers. Require the current PR to be the first unmerged member and to target the stack's target branch. A lower PR that is closed without merging still blocks this workflow. The native merge API includes open PRs below the selected PR, so do not select a higher member to merge multiple PRs. Keep every other member in the stack.

Check that the target allows a direct squash merge. Stop if it requires a merge queue or disallows squash. Honor any rollout prerequisites for the selected PR; a merged prerequisite is not necessarily deployed.

Recheck membership after each push and CI wait, and immediately before submitting the merge. Stop if the stack scope or target changes. Only update the checked-out branch. Do not edit stack membership, update other branches, or prevent GitHub from retargeting the remaining members after the merge.

## Judge outstanding questions

Human approval is necessary but not sufficient to merge. Independently assess whether the PR has
any open question, request, or worthwhile feedback that might reasonably lead to another commit
on the branch or needs a human decision before merging.

Use judgment rather than treating thread-resolution state as the decision:

- Treat an item as blocking when it raises a plausible correctness, security, data-loss,
  acceptance-criteria, behavior, compatibility, maintainability, or meaningful clarity concern
  that the current head does not clearly address.
- Treat a direct unanswered question or requested change as blocking when a reasonable answer
  could change the implementation, tests, documentation, or scope.
- Consider unresolved review threads, pending human reviews, top-level PR comments, and later
  replies. A human approval elsewhere does not cancel a separate outstanding concern.
- Inspect the comments attached to each newly submitted human review, including an approving
  review. Approval with a question, requested change, or worthwhile concern is still blocking
  when it could reasonably justify another commit or a human decision.
- Do not block solely because a thread is unresolved when the feedback is clearly obsolete,
  already addressed by the current head, explicitly withdrawn, explicitly accepted as
  non-blocking, purely informational, praise, or a trivial preference that would not justify
  another commit.
- Do not assume a resolved thread is safe when later discussion, the current diff, or another
  comment shows that the underlying question remains open.
- If the disposition is unclear, stop and report the exact item and why it could affect the
  branch. Ask the user to decide; do not merge by default.

Repeat this judgment from freshly paginated discussion data after every push, after each CI wait,
and immediately before the merge attempt.

## State machine

Keep the PR number, base branch, current local branch, upstream remote head branch, last
incorporated target commit, and a set of retried check identities. Re-read GitHub state and the
complete PR discussion after every push and before every merge attempt. Never rely on a previously
read approval, discussion judgment, check result, PR head, or target head.

### 0. Wait for human approval

If preflight finds no current qualifying human approval, wait within the original deadline using
the foreground polling discipline above. After each wait:

1. Re-read the PR state, draft status, head commit, complete paginated review history, complete
   conversation, review comments, and review threads.
2. Recompute each human reviewer's latest non-dismissed review.
3. Stop immediately on `CHANGES_REQUESTED` or on any blocking or ambiguous outstanding question.
   Report the exact review or comment and why it could affect the branch.
4. If a human submits `APPROVED`, inspect that review's comments and all other current discussion
   with the outstanding-question judgment. Proceed only when the approval is current and no
   feedback reasonably needs another commit or a human decision.
5. If approval is still absent and discussion remains non-blocking, continue waiting. Do not
   update, validate, push, or merge the branch merely to make progress while approval is pending.

When invoked after approval, this state completes immediately. If approval later disappears or is
dismissed after a push, return to this state and wait for reapproval within the same original
deadline.

### 1. Incorporate the target branch

Check the deadline, then fetch the PR's base branch from `origin`. Merge
`origin/<base-branch>` into the current PR branch with a normal merge. Never rebase.

- If the target commit is already an ancestor of `HEAD`, continue without creating a commit.
- If the merge succeeds and changes the branch, run the repository's relevant validation, then
  check the deadline and push normally to the configured upstream. Never force-push.
- If the merge conflicts, inspect the base, target, and both sides of every conflict. Resolve only
  when the correct result is clear and preserves both the target branch's intent and the PR's
  intent. Run relevant validation, complete the merge commit, and push normally.
- If any resolution is ambiguous or would intentionally change behavior, abort the merge when
  safe, preserve the clean pre-merge state, ask the user to decide, and report the ambiguous
  conflict outcome. Do not guess.

Conflict resolution does not itself require a new approval. However, immediately after every
push, re-read the PR head and the complete review history using the preflight review algorithm.
If GitHub has not yet exposed the pushed commit as the PR head, wait within the deadline and read
it again; stop if it exposes a different unexpected head. If GitHub dismissed the qualifying
approval, return to the human-approval wait. Stop if a latest human `CHANGES_REQUESTED` review is
now blocking. Re-read all PR discussion and stop if the outstanding-question judgment finds a
blocking or ambiguous item.

### 2. Wait for CI

Read all checks reported for the current PR head. Treat only `SUCCESS`, `NEUTRAL`, and `SKIPPED`
as acceptable terminal conclusions. Wait while any check is queued, expected, pending, requested,
waiting, or in progress. A reported non-neutral check must succeed; missing required checks,
failures, errors, cancellations, timeouts, action-required states, and startup failures do not
pass.

Before each wait, check the deadline. After each wait, re-read the PR state, PR head, approvals,
blocking reviews, complete PR discussion, and full check set. Stop immediately if the PR closes,
becomes draft, changes head unexpectedly, gains a blocking review, or has a blocking or ambiguous
outstanding question. If the PR loses its current human approval, return to the human-approval
wait; do not discard already completed checks for an unchanged head.

For a failed GitHub Actions check:

1. Identify its workflow run and job from check metadata.
2. Inspect run/job conclusions, annotations, and failed logs with `gh run view`, `gh api`, and
   `gh run view --log-failed` as appropriate.
3. Retry only when there is concrete evidence of a flake: runner or service infrastructure
   failure, network interruption, unrelated timeout, or a known nondeterministic failure
   signature. Do not infer flakiness merely because a check passed previously.
4. Treat assertion, compile, lint, type, migration, and test failures as substantive by default.
5. Retry each distinct failed check identity at most once. Prefer a job-level rerun. Use a
   run-level failed-job rerun only when it cannot accidentally retry an already exhausted or
   substantive failure. Record the check identity and evidence before retrying.

Check the deadline immediately before a retry. Non-GitHub-Actions failures are non-rerunnable
unless their provider exposes a safe, explicit retry that obeys the same one-retry limit. Stop on
substantive failures, non-rerunnable failures, or exhausted retries, and report concise evidence.
Include every retried flake in the final outcome even if CI later passes.

### 3. Recheck the target

After CI passes, check the deadline and fetch the base branch again. If its commit differs from the
last incorporated target commit, return to target incorporation: merge it, push any resulting
update, re-read approval state, and restart CI evaluation for the new PR head.

Continue until CI passes for a head that incorporates the freshly fetched target.

### 4. Apply the fresh final gate

Immediately before merging, freshly read local refs and GitHub state. Require all of these at the
same time:

- the PR is open and non-draft
- the PR is mergeable, with no policy or merge-state blocker
- the worktree is clean
- the configured upstream is exactly `origin/<PR-head-branch>`
- local `HEAD`, the fetched upstream commit, and the PR head commit are identical
- the freshly fetched target commit is an ancestor of `HEAD`
- the complete-review-history algorithm finds a current, explicitly submitted human approval
- no human reviewer's latest non-dismissed review is `CHANGES_REQUESTED`
- the freshly paginated PR discussion passes the outstanding-question judgment
- every reported non-neutral check for the current PR head has an acceptable terminal conclusion

If any gate is pending because the target or checks advanced, loop through the corresponding
update and CI states within the original deadline. Stop on approval, policy, permission, or other
non-recoverable failures.

### 5. Squash-merge and confirm

Check the deadline. For a standalone PR, run `gh pr merge <number> --squash`, guarding the expected head commit when the installed `gh` version supports it. Do not pass `--delete-branch`, auto-merge, or administrator-bypass options. Do not answer prompts by enabling auto-merge.

For a native stack member, use the [asynchronous merge endpoint](https://docs.github.com/en/rest/pulls/pulls?apiVersion=2026-03-10#merge-a-pull-request-asynchronously) for the selected PR only. Validate the owner, repository, PR number, and head SHA before using them in the command. Do not use the top PR's number unless it is the selected PR.

```sh
gh api --method PUT 'repos/OWNER/REPO/pulls/NUMBER/merge-async' \
  -H 'X-GitHub-Api-Version: 2026-03-10' \
  -f 'sha=EXPECTED_HEAD_SHA' -f 'merge_method=squash' -f 'merge_action=direct_merge'
```

For a pending response, require a valid operation UUID and confirmation of the requested head SHA, method, and action. Poll only that operation's status endpoint within the original deadline. Honor `Retry-After` and back off between reads. If GitHub reports an existing operation, follow it only if its head SHA, method, and action match exactly. If acceptance is uncertain, check the PR and operation status rather than submitting again. Treat an enqueued result as queued, not merged; do not start a second operation.

GitHub may automatically delete the remote head branch after merging. Do not treat this setting
as a merge blocker or change it.

If GitHub rejects the attempt because the target branch or checks advanced, re-read state and loop
through target incorporation, CI, and the fresh final gate within the deadline. Stop rather than
retrying when rejection is due to policy, permission, approval, or a substantive check failure.

After a successful command, query the PR again and require state `MERGED` with a non-null merge timestamp. For a stack, also verify that the ordered membership is unchanged and that higher PRs that were open remain open. GitHub may retarget or rebase them. Report the squash merge commit when GitHub provides it.

## Outcomes

Keep the final report concise and use the applicable outcome:

- **Success:** PR number, confirmed squash merge commit, and any retried flakes with their evidence.
- **Timeout:** the state being attempted when the original eight-hour deadline expired.
- **Outstanding question:** the exact review thread or conversation item, why it may justify
  another commit or decision, and what must be resolved before merging.
- **Ambiguous conflict:** conflicted paths and the behavior or intent decision the user must make.
- **Retried flake:** check identity, concrete flake evidence, and retry result; include this within
  success or the eventual stopping outcome.
- **Substantive CI failure:** failed check, terminal conclusion, and the shortest useful evidence
  from annotations or logs.
