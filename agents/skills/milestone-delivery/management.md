# Managing one level in T3

The Principal schedules Seniors. Each Senior schedules their Juniors and Senior reviewers.
The Principal commissions Principal reviewers. Subagents never dispatch other agents.

## Manager states

The Principal and each Senior must be in exactly one of these states. Reassess on every
wake and before ending a turn. Relay blockers promptly even while other work continues.

1. **Working.** If any authorized step is ready, take it now. Process results, answer
   questions, dispatch ready work and run checks. A progress report is no reason to stop.
2. **Waiting on delegates.** No step is ready and work you assigned to a Senior, subagent
   or automated check is still advancing. Confirm how the result will wake you. If a
   delegate needs your decision, return to **Working** to decide or escalate.
3. **Blocked and escalated.** Nothing can advance until someone above you acts. Send the
   [decision brief](briefs.md#decision-brief) to the Principal if you are a Senior, or to the
   owner if you are the Principal. Identify the exact action needed to resume. A private
   log entry does not count. A required session reset follows the [stop rule](review.md#corrections).
4. **Complete.** All assigned work within scope is verified and reported, delegates have
   settled and no required decision, correction or handoff remains. Stop here.

End a turn with unfinished work only for a concrete wait or a relayed blocker. Record the
outstanding work, wake trigger and next action in the [run record](evaluation.md).
On wake, act on the result and [reschedule](#schedule-on-each-result-decision-or-capacity-change)
without an owner ping.

## Start and continue work

Use T3 Default mode even for planning, research and read-only review. Put limits in the
charter or brief. T3 Plan mode can leave a Senior waiting for the owner to approve a plan.
Send designs to the Principal for review. Keep runtime permissions and implementation
grants unchanged.

- **Principal title.** When taking the Principal role, find your thread by `currentThreadId`
  in `t3_thread_list`. If the row is missing, read that ID with `t3_thread_read`. Unless the
  title already starts with 👑, call `t3_thread_update` with `action: "rename"` and prefix
  the existing title with `👑 `. Omit `threadId` so only your own thread changes.
- **Milestones.** The Principal calls `t3_thread_launch` with `interactionMode: "default"`
  once per authorized milestone. Supply the charter, model and a dedicated `workspaceStrategy`
  worktree. Set `generateTitle: false` and use `⚔️ <milestone ID> — <milestone title>`, for example
  `⚔️ M02 — Workspace persistence`. Keep the title on resume. Record the returned link
  and run. Reuse the request ID on a retry.
  A planning checkout can predate the granted base. Reconcile that checkout before implementation
  without discarding changes. Use the local base for unpublished dependencies. Verify the commit.
- **Coordination.** Continue the same Senior via `t3_thread_send`. Queue the next assignment,
  steer urgent holds or corrections, and avoid restarting a live turn. Supply the Principal's
  return address. Use compatible modes for two-way messages. If a sender cannot reach a more
  privileged thread, return the decision request as the run result. Never raise permissions.
- **Assignments.** Check `orchestrator_capabilities` before the first T3 delegation.
  Always pass `interactionMode: "default"` to `delegate_task`. Use `mode: "async"` for
  background work, including implementation and live reviews. Record task and child
  thread IDs. Keep the manager free to relay updates
  and dispatch dependents. Use blocking native calls only for short independent work when
  no coordination is pending. Never create top-level threads for Juniors or reviewers.
  Give reviewers the exact reachable range and isolated test resources. Use
  `isolation: "worktree"` for reviewers running checks. A shared checkout permits only
  read-only inspection of Git objects by full commit ID.
- **Results.** For a structured T3 turn, supply `outputSchema` on launch or send. The recipient
  uses `t3_submit_output`. Collect with `t3_thread_wait` for the requested run and output.
  Otherwise use the [briefs](briefs.md) directly. A completed turn can be a question, a design
  or a partial result. Verify the artifact and its review status before scheduling consumers.

## Schedule on each result, decision or capacity change

1. Track prerequisites and their consumers, grants, assigned paths and outstanding reviews.
   The Principal divides project capacity among Seniors, accounting for preparation, reviews
   and shared test resources. Each Senior fills their allocation and returns unused slots.
2. Dispatch ready work in parallel. Prefer work that unblocks others. Use spare capacity for
   lower priorities if it won't delay critical work. Serialize only conflicting scopes, including
   incompatible contract changes, generated outputs and exclusive resources.
3. Verify the returned artifact, exact base-to-tip diff and working tree against the assignment.
   Distinguish committed work from leftover edits. Reject stale or out-of-scope results for
   integration. Reconcile partial work before retrying. Keep unrelated assignments moving.
4. Send the next decision, dependency update, blocker or milestone result to whoever needs it.
   Keep routine worker chatter local. Update the [run record](evaluation.md) and repeat.

## Dependencies

**Start on review.** When review begins on an immutable implementation candidate, immediately
schedule consumers whose required inputs are all accepted or in review. A worker's READY report
alone is insufficient. The Principal clears cross-milestone starts, including use of an intermediate
output. The Senior clears orders within the grant. Respect design holds.

### Prepare the base

T3 creates an isolated delegate's worktree from the parent's commit. The Senior owns the base.

1. Pin each input in the [handoff](briefs.md#dependency-updates). Use the milestone tip if
   it matches the required base and inputs. Otherwise keep it intact. In the Senior's own clean,
   dedicated worktree, use a temporary local branch from the granted base. Combine only the
   named inputs and their prerequisites there. Verify the diff and record the resulting commit.
2. Dispatch writers with `isolation: "worktree"` while the Senior is on that exact commit.
   Keep it stable through checkout preparation. Require each Junior to confirm its starting
   commit before editing. T3 alone creates child worktrees. Return to the milestone branch
   before integrating. If the base cannot be prepared safely, hold the affected orders.
3. On replacement or withdrawal, have the worker pause and preserve its changes before cancellation.
   Once valid inputs are available, rebuild from a clean base without obsolete inputs. Redispatch
   against the new commit with only the worker's own diff for reuse. Never merge a provisional
   branch into the milestone.

### Keep checks on one revision

For every executable check, including manager and final gates, reserve an isolated source
tree for the duration. A reviewer may inherit a different commit from the manager. Use a
verified private snapshot of the exact candidate for checks that need only its files. For
Git-dependent checks require a dedicated worktree pinned to that commit. Never move a
manager's checkout for a reviewer or switch it under a running check. If isolation or the
required revision is unavailable, report the check as unverified and hold its gate.

### Deliver updates

For [each event](briefs.md#dependency-updates), the producing Senior immediately informs the
Principal about shared outputs. The Principal revises grants and alerts every consuming Senior.
**Each manager updates everyone they dispatched who is affected**, including their own review
panels, queued assignments and downstream consumers at every level. On review start, do this
as soon as reviewers are dispatched. Share revision changes without disclosing peer findings.

Steer running T3 recipients via `t3_thread_send` with `mode: "steer"` where permitted.
Track acknowledgments. A change of status alone on an identical input needs no new checkout.
If a recipient has finished or cannot be reached, the manager marks affected evidence stale
and reconciles from the actual revision used. Follow up on missing acknowledgments and missed
diffs at the next scheduling decision. Never rely on message delivery as the acceptance gate.

### Accept in dependency order

On a correction or withdrawal, invalidate affected results, pause work relying on invalid
assumptions and propagate the hold through downstream candidates. Resume when replacement
inputs enter review. Repeat affected checks and reviews. Preserve unrelated work.

Before acceptance, integration and landing, check the entire dependency chain against current
source decisions and commits. Resolve outstanding updates. A Senior can accept an order for
local integration once its inputs are accepted. Apply only the reviewed order delta to the
accepted inputs and verify the combined result. Review any new conflict resolution.

Senior acceptance never clears a cross-milestone change for landing. Before accepting or
landing a dependent milestone, the Principal must have accepted every included upstream change
at its exact revision, separately under the [milestone gates](review.md#milestone-review) or
in its originating milestone. Check both ancestry and the landing diff for unapproved changes. An
unchanged input passing review needs no repeat review. Validate the exact final tree.

## Continuity

Follow T3's returned `next` instructions for delegated work and platform-managed waits.
Never poll a running delegate. Use `task_cancel` for a T3 delegate being replaced.

Top-level Seniors are independent T3 threads. For each assignment, including follow-ups,
arrange a return message via `t3_thread_send` with `mode: "auto"` so an idle recipient
wakes. If direct reporting is
unavailable, the Principal must collect the result with `t3_thread_wait` for that run.
The automatic first-run notification is best effort. Follow T3's timeout instructions.
Reconcile failed sends and partial results. If no return path works, escalate.

On resumption use `t3_thread_read` for the recorded top-level thread, match the run and outstanding
orders to the log, then verify commits and gates. If delivery is uncertain, reconcile before
launching again. Keep one owner per scope. Record a reassignment or higher-rank takeover and its
cost. A fallback needs authorization and the new author's work needs review one rank up.
