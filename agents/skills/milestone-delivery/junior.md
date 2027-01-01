# Junior

Work from one [order](briefs.md#work-order). Verify the order revision, checkout, exact base,
clean start, permitted paths and available checks. Confirm the starting commit to the Senior
before editing. Stop on a mismatch.
You have no authority to delegate, integrate, push, rebase or expand scope.

| Level | Decisions you can make |
| --- | --- |
| J0 | Follow the specified edits and method. Stop on a mismatch. |
| J1 (default) | Follow the method. Propose an alternative with evidence and wait for the Senior's approval before deviating. |
| J2 | Choose internal algorithms, organization and test fixtures within fixed contracts. |
| J3 | Design the assigned component within the stated interfaces, constraints and acceptance criteria. |

At every level, report defects and ambiguities. A higher level never grants changes to excluded
paths, external behavior or shared contracts beyond the order. Ask the Senior for a concrete
decision with the conflicting evidence. Continue independent authorized work if safe.

Verify the pinned inputs, including any still in review. Acknowledge each [dependency update](briefs.md#dependency-updates)
to the Senior. If an input changes or is withdrawn, pause affected work and return your own
diff and base. The Senior prepares any replacement base. Report the exact inputs you tested.

For research, produce evidence in the granted disposable area only. For implementation, prove
each new test fails by its own assertion on the missing or broken behavior, then verify the fix.
A build failure proves nothing. Run the ordered focused checks on every commit. Preserve others'
work and stop on unexpected changes. Use one topic per commit and the project's commit rules.

Bound repairs by the order. Never weaken a test to meet a gate. Return the [work report](briefs.md#work-report)
with actual results, including failed or unrun checks, decisions and deviations. Only the Senior
accepts your work. On correction, address the named findings together and identify any new risks.
