# Managing one level in T3

The Principal schedules Seniors. Each Senior schedules their Juniors and Senior reviewers.
The Principal commissions Principal reviewers. Subagents never dispatch other agents.

## Start and continue work

- **Principal title.** When taking the Principal role, find your thread by `currentThreadId`
  in `t3_thread_list`. If the row is missing, read that ID with `t3_thread_read`. Unless the
  title already starts with 👑, call `t3_thread_update` with `action: "rename"` and prefix
  the existing title with `👑 `. Omit `threadId` so only your own thread changes.
- **Milestones.** For each authorized milestone the Principal calls `t3_thread_launch` once
  with the charter, selected model and a dedicated `workspaceStrategy` worktree. Set
  `generateTitle: false` and use `⚔️ <milestone ID> — <milestone title>`, for example
  `⚔️ M02 — Workspace persistence`. Keep the title on resume. Record the returned link
  and run. Reuse the request ID on a retry.
  A planning checkout can predate the accepted base. Reconcile that checkout before implementation
  without discarding changes. Use the local base for unpublished dependencies. Verify the commit.
- **Coordination.** Continue the same Senior via `t3_thread_send`. Queue the next assignment,
  steer urgent holds or corrections, and avoid restarting a live turn. Supply the Principal's
  return address. Use compatible modes for two-way messages. If a sender cannot reach a more
  privileged thread, return the decision request as the run result. Never raise permissions.
- **Assignments.** Use T3's subagent controls. Follow the active harness rules for native
  delegation versus `delegate_task`. Check `orchestrator_capabilities` before the first T3
  delegation. Use `delegate_task` for a separate worktree, another provider or explicit settings.
  Request `isolation: "worktree"` for independent writers and verify the prepared base.
  Give reviewers the actual committed range and isolated test resources. Never create top-level
  threads for Juniors or one-off reviews.
- **Results.** For a structured T3 turn, supply `outputSchema` on launch or send. The recipient
  uses `t3_submit_output`. Collect with `t3_thread_wait` for the requested run and output.
  Otherwise use the [briefs](briefs.md) directly. A completed turn can be a question, a design
  or a partial result. Only a manager's explicit acceptance releases a dependency.

## Schedule on each result, decision or capacity change

1. Maintain the ordered queue, prerequisites, current authorizations, available capacity,
   assigned paths and outstanding reviews. The Principal budgets preparation separately.
   The active Senior controls the implementation slots. Reserve room for reviews and shared
   test resources. Never multiply a project limit by the number of Seniors.
2. Fill available slots with ready work. Prefer work that unblocks others. Serialize conflicting
   writes, generated outputs and incompatible test resources. While a dependency is in review,
   prepare its consumers. Release dependent implementation against accepted inputs. Recheck
   affected consumers when an input changes.
3. Verify the returned artifact, exact base-to-tip diff and working tree against the assignment.
   Distinguish committed work from leftover edits. Reject stale or out-of-scope results for
   integration. Reconcile partial work before retrying. Keep unrelated assignments moving.
4. Send the next decision, accepted dependency, blocker or milestone result to whoever needs it.
   Keep routine worker chatter local. Update the [run record](evaluation.md) and repeat.

## Continuity

Follow T3's returned `next` instructions for delegated work. Never poll a running delegate.
Use `task_cancel` for a T3 delegate being replaced. A top-level Senior is independent. Its first
completion notification is best effort. Arrange an explicit report or wait for the relevant run
when a decision depends on it. Check that child work has settled before closing a milestone.

On resumption use `t3_thread_read` for the recorded top-level thread, match the run and outstanding
orders to the log, then verify commits and gates. If delivery is uncertain, reconcile before
launching again. Keep one owner per scope. Record a reassignment or higher-rank takeover and its
cost. A fallback needs authorization and the new author's work needs review one rank up.
