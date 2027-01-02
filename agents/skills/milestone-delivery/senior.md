# Senior owning a milestone

Own the milestone through acceptance. Keep the design, work orders, evidence and open questions
in your thread. You decide technical matters within the charter. Consult other Seniors about
interfaces and send unresolved cross-milestone choices to the Principal.
Follow the [manager states](management.md#manager-states). If a grant or acceptance is
the only thing missing, request it from the Principal before yielding. Submitting a
milestone for review does not complete it.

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
- Propose sequencing to the Principal. Identify work that can start independently and intermediate
  outputs that could unblock other milestones. Reconcile assumptions with the actual inputs
  before starting each scope. Return changed decisions for review.

## Execution

1. Confirm the Principal's grant covers the order, design revision, base and external inputs. Hold any
   affected order until required design approval arrives. Preparation alone grants no project edits.
2. Follow the [management loop](management.md) for dispatch, provisional bases and updates.
   Choose discretion for each order. Answer questions, approve or decline proposals and issue
   a revised order when its scope, inputs, contract or evidence changes.
3. Verify each [work report](briefs.md#work-report), run [review](review.md), and
   [integrate in dependency order](management.md#accept-in-dependency-order). Verify combined
   behavior at the seams between orders. Assign new behavior as reviewed work.
4. Reconcile the lifecycle inventory with the actual integrated behavior. Provide the
   [milestone report](briefs.md#milestone-report) to the Principal. Remain responsible
   for corrections through acceptance. Never declare your own milestone accepted.
