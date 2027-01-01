---
name: milestone-delivery
description: Coordinate a T3 project through a Principal, milestone-owning Seniors and Junior subagents. Use only when the owner or project explicitly selects milestone-delivery. Leave dev-process assignments and ordinary edits alone.
---

# Milestone delivery in T3

The owner (Big Boss) starts the Principal thread manually. Keep it as the project's memory.
Each milestone has one Senior in a persistent T3 thread. Juniors and fresh reviewers are subagents.
Rank determines authority and model capability. An assignment determines the work. A reviewer
can have the same rank as a manager without sharing that manager's context.

## Start with your assignment

| You are | Read | Your decision |
| --- | --- | --- |
| Principal | [Principal](principal.md) and [Management](management.md) | What to deliver, in which order, within the owner's direction |
| Senior owning a milestone | [Senior](senior.md) and [Management](management.md) | How to deliver and verify that milestone |
| Junior | [Junior](junior.md) and your work order | Only the choices delegated in the order |
| Reviewer | [Reviewer brief](review.md#reviewer-brief) and your assignment | What the evidence establishes |

A fresh reviewer follows the review assignment even at Principal rank. Only the two managers
schedule work. If your assignment is unclear, resolve it with the sender before acting.

## Authority

- The owner reviews the Principal's direction, milestones and proposed tradeoffs. The Principal
  reviews Senior designs and integrated milestones. Seniors review Junior results. A fresh agent
  of the reviewing rank may perform the review. The responsible manager records acceptance.
- Resolve questions with peers and the immediate manager. Only the Principal escalates unresolved
  product decisions to the owner. Relay refusals verbatim. Never bypass a required human approval.
- Maximize useful parallelism across milestones and within each milestone. Only the Principal
  authorizes implementation scopes and cross-milestone sequencing. Seniors schedule within
  those grants. Planning and isolated research can proceed ahead of implementation.
- Start eligible dependents when their inputs enter review. Keep their results provisional
  until those inputs are accepted. Only the Principal can clear cross-milestone inputs for
  landing. Follow the [dependency rules](management.md#dependencies) at both levels.
  Design approval alone never starts implementation.
- Follow the owner's scope, repository instructions and T3 permissions. A brief cannot authorize
  a push, deployment, destructive operation or a new thread the owner did not authorize.
  Keep planning-only requests read-only unless experiments are explicitly in scope.
- Use [handoffs](briefs.md) for each boundary and [evaluation](evaluation.md) for the run record.
  During read-only work use the T3 thread for records. Otherwise use ignored project scratch.
  Tracked work must stand alone.

## Project settings

Read the project's overlay or instructions. Reuse applicable settings. Resolve missing decisions
with the owner before the affected step. Do not require a new configuration file.

- Confirm the owner wants a Senior T3 thread per milestone before launching any. Record approved
  cloud models and effort by rank, independent reviewer families, thread environments, concurrent
  workers and test resource limits. Use J1 unless the order specifies another level. Start
  with Claude and GPT for independent correctness coverage. See [review](review.md).
- Establish the project base, focused and full checks, high-risk areas, ledger, scratch locations,
  commit and landing policy, reserved decisions and any explicit exceptions.
- Keep existing dev-process projects on that process unless the owner selects this one.
  Do not run both sets of instructions for a change.
