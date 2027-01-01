# Architecture and lifecycle reviews

The Principal runs both reviews project-wide at intake, when a major architectural change
alters assumptions, and on owner request. Record the inspected revision, areas covered,
evidence and gaps. Each Senior checks both questions within the milestone, including connected
callers and shared state. Reuse an applicable independent assessment. Revisit only gaps and
changed assumptions unless the owner asks for a fresh review. Send wider issues to the
Principal. These reviews produce proposals. They grant no implementation authority.

## Design from scratch, then compare

1. Give a fresh reviewer the current requirements, real workloads, observed failure cases and
   external obligations. Withhold prior design rationales for the first pass. Ask this question.

   > Knowing what we know today, how would you build this from scratch if no previous
   > implementation decision constrained you?

   Ask for the smallest coherent design, ownership of data and behavior, failure handling,
   and what can disappear. Distinguish essential requirements from accidental constraints.
2. Compare that proposal with the actual project. Restore migration, compatibility and
   operational constraints. For each difference, identify the benefit, evidence, transition
   cost, risk and smallest independently verifiable step. Include what is already better
   in the current system. A fresh design is a hypothesis.
3. Prefer removing an unnecessary responsibility before reorganizing it. Use Ponytail's
   simplification criteria to challenge new layers. Keep only improvements that earn their
   cost. Record rejected ideas with reasons. The Principal takes direction changes to the
   owner. Approved steps enter normal charters and work orders.

## Make implicit state machines explicit

Trace every lifecycle in scope from entry points through storage, background work, clients
and recovery. Look for combinations of flags, nullable values, timestamps, callbacks, jobs
and scattered guards. Confirm that the current state actually constrains the next event.
Independent facts do not form a machine just because they are booleans.

For every confirmed implicit machine, record the following in the project inventory.

- **Identity and evidence.** Entity, authority, code locations, all readers and writers,
  inferred states, initial and terminal states, invalid combinations and unexamined paths.
- **Transitions.** For each event record source state, guard, destination, side effects
  and response to invalid, repeated, late or concurrent events. Include restart and recovery
  where applicable. Separate observed behavior from intended behavior.
- **Conversion.** Propose one explicit representation and an owner. Name the risk removed
  or simplification gained, compatibility constraints, acceptance checks and disposition.

First try to remove redundant state. Otherwise use the smallest representation that makes
the transitions clear, such as a tagged union and a single transition function. Avoid a
second source of truth or a framework by default. For example, mutually exclusive pending,
completed and cancelled outcomes can replace two flags that also permit both final outcomes.

Prioritize conversions that eliminate a credible failure or meaningfully simplify the design.
Track the rest with their proposed representation, reason for deferral and revisit trigger.
Do not claim an exhaustive inventory while areas remain unexamined. Convert through reviewed
implementation orders only. Preserve external contracts unless a change is explicitly approved.
Verify allowed and forbidden transitions and relevant failure paths against real callers.
Close an entry only after checking that every writer respects the same rules.
