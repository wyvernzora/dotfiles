# Review and acceptance

## Reviewer brief

Review the assigned immutable range. Use full commit IDs for Git inspection. Run checks
only on [isolated source](management.md#keep-checks-on-one-revision). Verify the base, tip
and inputs before testing and confirm the same source afterward. Discard results on drift.
Leave the candidate untouched. Cover every assigned question. A settled choice can
still contradict the charter. Zero findings is valid.

Report your range, declined checks verbatim and evidence per question (verified, defect or
unverified). For defects include location, reproduction, trigger, observable effect and
whether a later fix needs a migration, incompatibility or data loss. The manager rates findings.
Acknowledge changed inputs and flag stale evidence. Never silently switch the candidate.
For lean assignments also read [Ponytail](#ponytail). For integration read [milestone review](#milestone-review).

## Who reviews

The project sets a list of distinct correctness lineages. Start with **Claude and GPT**.
Require at least two. A different model version, effort or provider serving the same family
does not add a lineage. Use one independent reviewer from **each** configured lineage at the
rank above the author. Adding a lineage adds a reviewer. Verify the actual model used. If a
lineage is unavailable, run independent checks that remain possible and hold acceptance.
The Principal may restore coverage or ask the owner to change the lineup. Only the owner
can change it. Record the decision, including which pending reviews it covers. Never silently
substitute or count missing coverage as clean.

Apply the panel to implementation changes and integrated milestones. Group related orders
into one reviewable change when their evidence belongs together. Review research for the
validity of its conclusions and designs for consistency with the charter at the next rank.
The owner reviews Principal work. A manager can commission fresh reviewers without delegating
the acceptance decision.

## Review a change

1. The Senior checks the complete diff from the recorded base to the proposed tip, scope,
   new test failures and focused gates on each commit. Compare claims to observed results.
   A proxy cannot close a criterion that requires direct evidence.
2. Dispatch the correctness panel and a separate Ponytail reviewer in parallel. All read the same
   immutable candidate. Withhold peer findings until all report. Give each correctness reviewer
   a different emphasis and full responsibility for the whole assignment. Follow the
   [update procedure](management.md#deliver-updates) throughout review and corrections.
3. Send the [reviewer brief](#reviewer-brief) with the outcome, decisions, open choices, severe
   failure cases, paths, commands, exact range, pinned inputs and numbered questions.
4. The manager applies [severity](severity.md), verifies disagreements and records reasons.
   Confirm deferrals with their reporters. Require correction of every Critical or Blocking
   defect. Batch corrections for the original author. Include the trigger, required result,
   regression proof, permitted paths and deliberate exclusions. Cheap cuts can ride along.

## Ponytail

Give the lean reviewer the installed **ponytail-review** skill, the exact range, expected
load and guarantees to preserve. Ask what can be deleted, reused or expressed more directly.
Trace callers before proposing a cut. Try substantive cuts in scratch and report behavior,
coverage and focused check results with and without them. Pass any correctness evidence to
the manager for triage. A shorter diff alone does not justify a change. No cuts is a valid
result. If the skill is unavailable, disclose that and run this lean check manually.
Never count the lean assignment as a lineage's independent correctness review.

## Corrections

Use the original worker context when its base is still valid. Use project-compliant commits.
Before a second correction, challenge the premise, consider deletion and identify the test
that would disprove the proposed fix. After two failed corrections on one issue, stop the
affected session. Send the evidence and recommendation up to the Principal, who asks the
owner for a reset with a sharper brief. Never bypass the limit by reassigning the issue.
Independent work may continue in other sessions.

Recheck the exact correction diff and affected behavior across all configured correctness
lineages. Give fresh reviewers the original requirements and relevant findings. Ask the lean
reviewer back for substantial additions. Reopen settled code only on new evidence. Route
behavioral or test assertion changes by a manager to review at the next rank.

## Milestone review

Principal reviewers examine the combined change against the charter, concentrating on contracts
between orders, actual user paths and failure recovery. Use the same independent panel and
correction procedure. Reuse verified order evidence. Run Ponytail here only on new integration
logic and duplication visible across orders. Avoid replaying individual reviews.
For high-risk work also commission a fresh whole-change review with no earlier
findings. Rotate its lineage between high-risk changes.

The Principal coordinates one full project check on the exact final tree. It can overlap final
review. Verify the artifact and results, including ledger updates. A changed tree needs fresh
validation. Diagnose failures in isolation and against the base. A failed gate never counts.
The Principal records acceptance only after [input reconciliation](management.md#dependencies)
and all required reviews, corrections and checks pass.
If landing is unauthorized, stop at ready to land.
