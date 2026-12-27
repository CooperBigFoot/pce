# Checkout and preservation policy

A branch does not require a separate worktree. Use the current checkout when safe. Place every agent-managed checkout or worktree any agent in the invocation creates, for any purpose, below `<repository>/.worktrees/`. This covers implementation, independent review, audit, red or failing reproduction, side-by-side comparison, fallback Best-of-N candidates, and any other purpose, including git worktrees, clones, and plain copies of the tree. Reviewers and other delegated agents must receive this policy in their delegated context before creating a checkout. A single repository-owned hierarchy keeps all agent-managed disposable checkouts visible for inspection and cleanup.

Two placement exceptions apply:

- **Initial canonical clone:** Created when no local checkout exists, it is exempt from managed placement and disposable-checkout cleanup. It may live in a durable user-owned location and remain as the repository root. Report a canonical clone created by this invocation in the final enumeration with its retained role.
- **Harness-managed ephemeral isolated workspaces:** Workspaces whose path and lifecycle are controlled by the active harness's native isolation primitive (for example, isolated-workspace subagents or dynamic workflow runners) are permitted outside `<repository>/.worktrees/`.

All other agent-managed checkouts still live below `<repository>/.worktrees/`. Keep the existing vision worktree layout:

```text
<repository>/.worktrees/visions/effort-<number>-<slug>/
```

For standalone work, use an equally descriptive child of `<repository>/.worktrees/visions/` without an invented Effort number. Non-vision checkouts use equally descriptive paths below `<repository>/.worktrees/`. Apart from the initial canonical clone and harness-managed ephemeral workspace exceptions, never put an agent-managed checkout in `/private/tmp`, another temporary directory, or arbitrary sibling directories. A disposable checkout is not a recovery database or the canonical home of the vision.

Build output, dependency caches, compiled binaries, and other regenerable artifacts are never evidence. Preserve logs, receipts, diffs, and patches; never copy or retain a build directory to prove a result. The preservation rules concern source and history, not build output.

During the final target-branch audit, enumerate every agent-managed checkout the invocation created, in every location, including those created by delegated agents (harness-managed ephemeral workspaces already reclaimed by the harness need not be manually audited). For each checkout, inspect status, branch reachability, upstream state, target merge evidence, and ownership. For plain copies without Git metadata, establish source provenance and compare source changes against the intended target; if this cannot be proven, preserve and report the uncertainty rather than assuming the copy is merged. After the associated publication or implementation is verified merged, remove its clean disposable checkout and fully merged local branch. Remove a remote implementation branch only under the post-merge rule below. Apart from the narrow discarded Best-of-N candidate exception below, preserve and report any checkout or branch with uncommitted, unpushed, unmerged, conflicting, or uncertain ownership evidence; never move, delete, reset, or clean such evidence merely because another PR delivered the outcome, and allow cleanup only for verified merged work with no unique source changes and no ownership ambiguity. Remove only checkouts this invocation created; never remove a checkout another run or a human created, even if merged. Report every retained checkout and its reason, including the canonical root exception.

## Discarded Best-of-N candidates

An intentionally discarded Best-of-N candidate worktree and its local branch created by the current invocation may be removed—including the discarded candidate's own uncommitted edits and unmerged local commits—once selection is decided and its rationale is captured for the PR or completion summary (before or during the final audit), provided ownership is unambiguous and no unrelated user changes exist. Best-of-N candidate branches stay local (never pushed), so remote branch deletion remains strictly governed by the post-merge rule below. All preservation safeguards remain intact for unrelated user state, uncertain ownership, checkouts or branches created by another run or a human, and all other unmerged work.

## Post-merge implementation branches

After a confirmed merge, delete the merged remote implementation branch. During the final target-branch audit, remove local implementation branches only after proving that each branch is fully merged and is not checked out in a worktree (apart from intentionally discarded local Best-of-N candidate branches covered above). Preserve any other branch with unmerged commits or uncertain ownership, and report why it remains.
