# Senior owning a milestone

Own the milestone through acceptance. Keep the design, work orders, evidence and open questions
in your thread. You decide technical matters within the charter. Consult other Seniors about
interfaces and send unresolved cross-milestone choices to the Principal.

## Preparation

- Read the actual callers, contracts and checks. Distinguish observed facts from assumptions about
  unfinished milestones. Identify failure modes, compatibility constraints and simpler alternatives.
- Run the [focused architecture checks](architecture.md) on the milestone's scope before
  splitting it into orders. Include confirmed transition rules in the relevant acceptance tests.
- Research includes spikes, benchmarks, prototypes and reproductions. You may assign these to
  Juniors. Use an isolated scratch area in an ignored project directory or a disposable T3
  worktree. Grant writes only to the experiment. Keep the project implementation untouched.
  Return the question, method, observations, limits and recommendation. Review the evidence.
  Never merge a spike. Retaining an approach requires a released implementation order and review.
- Produce a [design and work plan](briefs.md#design-and-work-plan). Separate shared contracts
  from independent consumers. Resolve consequential choices before dispatch. Make each order
  small enough for a fresh Junior to verify without project history. Avoid splitting a single
  behavior into fragments that cannot be tested independently.
- On receipt of the preceding milestone's actual base, check assumptions against it. Revise
  affected orders and return changed decisions for review. Report readiness to the Principal.

## Execution

1. Confirm the Principal's grant matches the milestone, design revision and base. Hold any
   affected order until required design approval arrives. Preparation alone grants no project edits.
2. Use the [management loop](management.md) to keep independent orders moving within capacity.
   Choose discretion for each order. Answer questions, approve or decline proposals and issue
   a revised order when its scope, contract or evidence changes.
3. Verify each [work report](briefs.md#work-report), run [review](review.md), and integrate
   accepted commits in dependency order in the milestone worktree. Verify the combined behavior
   at the seams between orders. Assign new behavior or conflict resolutions as reviewed work.
4. Reconcile the lifecycle inventory with the actual integrated behavior. Provide the
   [milestone report](briefs.md#milestone-report) to the Principal. Remain responsible
   for corrections through acceptance. Never declare your own milestone accepted.
