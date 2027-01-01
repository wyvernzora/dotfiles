# Handoffs

Use these fields as short Markdown headings or structured output when requested. Write each brief
for a fresh recipient. Include the actual decisions, commands and reachable sources. Never send
unfilled instructions. Keep the same ID across revisions and name the superseded revision.

## Milestone charter

Principal to Senior.

- **Assignment.** Milestone ID, revision, owner thread, return address, preparation or implementation.
- **Outcome.** User-visible result, non-goals and observable acceptance criteria.
- **Boundaries.** Dependencies, known contracts, assumptions, architectural constraints, decisions
  delegated and reserved, risk areas, resources and project gates.
- **Release.** For implementation, include the Principal's grant with design revision, authorized
  scopes, exact base and inputs, held decisions, capacity and integration order.

## Design and work plan

Senior to Principal.

- **Design.** Alternatives considered, chosen behavior, interfaces, failure and recovery paths.
- **Review needed.** Decisions requiring advance approval, reversible choices and open questions.
- **Architecture.** Simpler alternatives, lifecycle changes and inventory entries affected.
- **Work.** Propose start order, independent scopes, shared writes and resources, intermediate
  outputs, capacity, integration order and evidence for each charter criterion. Include research
  findings and assumptions to revisit at release.

## Dependency updates

- **Grant or order.** Record the base and each input's producer, deliverable, exact commit
  and status (in review, Senior accepted, Principal accepted or withdrawn). Link acceptance
  to the responsible manager's decision. Report the revisions actually used and tested.
- **Producer to consumers.** Announce review start, every correction or change, withdrawal and
  acceptance. Identify the output, previous and current revisions, status, changed assumptions
  and action needed. Send each code change as a diff or a reachable exact diff range. If no
  replacement exists, send the hold immediately.
- **Acknowledgment.** Confirm which revision you used, the latest update received, what must
  change and what needs rechecking. Resolve gaps with the sender. Never roll back to an older
  input because its message arrived late.

## Work order

Senior to Junior. Supply a concrete value for each applicable field.

```yaml
id: M04-W07
revision: 1
kind: implementation
discretion: J1
depends_on: []
objective: Require the generated client to have the exact filename client.ts.
read: [packages/api/orval.config.mjs]
write: [packages/api/scripts/generate.mjs, packages/api/test/generate.test.ts]
fixed: [Keep the type output check and the existing failure message.]
method: Check membership of the exact path in the generated output map.
delegated: [Fixture names]
acceptance:
  - Valid generation succeeds.
  - Generating client.tsx instead fails even when types were produced.
evidence: Show that the wrong-name case fails its assertion before the fix and passes after it.
escalate_if: [The generator configuration or public interface must change.]
repair_budget: One focused retry before reporting the failure.
```

This example illustrates the behavioral fields. Complete every dispatch with the following.

- **Execution.** Senior contact, order revision, exact base, checkout, allowed and forbidden
  operations, scratch, setup, resources, exact checks, cleanup and expected artifact.
- **Boundaries.** Name the relevant callers and examples, protected behavior and
  [pinned inputs](briefs.md#dependency-updates). Specify what to do when time or attempts
  run out. For J0 give exact edits.
  For J2 or J3 state which design choices are open instead of prescribing them.
- **Research variant.** Set kind to research. Replace project writes with the disposable location,
  product acceptance with a question and distinguishing observation, and the commit with a
  reproducible experiment report. A negative result can satisfy the order.

## Work report

Junior to Senior. Return the ID, revision and one outcome.

| Outcome | Senior's next action |
| --- | --- |
| READY | Inspect the artifact and evidence, then review |
| BLOCKED | Supply the missing dependency or resource |
| AMBIGUOUS | Decide the open question and amend the order |
| CONFLICT | Resolve a contradiction with the source or contract |
| FAILED | Diagnose the exhausted attempt and decide how to recover |

Include base and tip or experiment location, actual changes, choices, proposals, departures,
assertion failures, check results, cleanup and remaining risks. For each criterion distinguish
direct evidence, a proxy and unverified behavior. Say exactly which decision would unblock work.

## Milestone report

Senior to Principal. Include charter and design revisions, integrated base and tip, tree identity,
evidence by criterion, independent findings and resolutions, outstanding risks, ledger changes,
gate results, cost and the requested decision. Keep the report separate from Principal acceptance.

## Decision brief

State the decision needed, what triggered it, affected work, feasible options and consequences,
recommendation with supporting evidence, and what can continue safely. Carry the answer back to
the affected briefs. Only the Principal brings unresolved decisions to the owner.
