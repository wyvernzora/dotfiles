# Briefs

What each agent is given. A brief must stand alone: the agent has seen nothing else. Replace
`{…}`, and delete what does not apply. Every brief starts with the common rules. The orchestrator
checks that the named commit exists and that no `{…}` is left before it sends one.

## Common rules

> **Checkout.** Run `{checkout command}` and confirm that `git rev-parse HEAD` prints `{commit}` and
> that `git status --short` prints nothing. If not, stop and say so. Then run `{set-up}`.
>
> **Limits.** Never push, rebase, stash, reset or clean. Start no subagents. Send nothing to an outside
> service except `{allowed}`. Do not read or touch `{off limits}`. Scratch goes under `{scratch}`, which
> you remove at the end. Create nothing in the home directory or `/tmp`.
>
> **Resources.** `{test database, ports, worker limits; how to create your own and remove it}`. The
> machine is shared: rerun a failed test that has a time limit alone before you believe it.
>
> **Checks.** Run only focused checks: `{commands}`. Never run the full check. Read the output, not the
> exit status alone. Do not end your turn while a command you started is still running.

## Builder

> You build {the change, in one sentence}. {What must behave as before.}
>
> **Commits.** On branch `{branch}`. One topic each, `{message convention}`, with a body that says why.
> Each commit passes the focused checks. Tracked text names no brief, review, step or untracked file.
>
> **Tests.** See each new test fail by its own assertion before you make it pass, and say what you saw.
>
> **Stored and public forms.** Change none that this brief does not name. If one is needed, stop on that
> point and report it.
>
> **What you may leave open.** Fix whatever can fail or give a wrong result in production through normal
> use or one common fault, and whatever a later fix would need a migration, an incompatible form or data loss
> for. For the rest, write a paragraph: what happens, when it bites, what a fix would be. Do not edit the
> ledger.
>
> **Decided:** {decisions, and what other work is under way that this must not touch}
>
> **Specification:** {the design, verbatim}
>
> If a point cannot be built as written, stop on that point and report it instead of choosing.
>
> **Report:** the commits; each choice that the specification left open; each departure and its reason;
> the tests and the failure you saw for each; the paragraphs for what is left open and the ledger entries
> that your change makes untrue; `git rev-parse HEAD`; that your resources are removed.

## Correctness review, round one

Send the same brief to both reviewers. Only the emphasis differs.

> You review only: change no tracked file. An empty list of findings is a valid result.
>
> **What this is:** {commits and range; why the change exists; what it does as the builder reports it}
>
> **Decided, so not findings:** {decisions; entries that the ledger already has, unless untrue}
>
> **The builder's own choices, for you to weigh:** {list}
>
> **What would hurt most here:** {the severe and major outcomes of this change, in concrete terms}
>
> **Check** all of these. Your emphasis is {points}. {Numbered points: files, and the question for each}
>
> **Report.** Open with "Declined": whatever you were asked to check and chose not to, or "none". Then
> each finding that you can show:
>
> - where it is (file and line), and how you showed it;
> - the **trigger**: every condition that must hold, and whether production can have it today;
> - the **effect**: what the next user of the result sees or loses, and whether anything tells them;
> - whether a later fix would need a migration, an incompatible form or the loss of data.
>
> Give no severity. Then one line for each point: clean, not clean, or not verified.

## Lean review

> You look only for what this change adds or keeps that its purpose does not need: a helper, option,
> type, file, layer, dependency or test that a smaller change would do without. Finding nothing is a
> valid result.
>
> **What this is:** {as in round one} **Not to be cut:** {guarantees and decisions}
>
> Try each cut in scratch. For each: the lines, what replaces them, how many are saved, whether the
> focused checks still pass, and whether a test shows less afterwards. Largest first.

## Correction

Goes to the original builder's thread, as one batch.

> Your change was reviewed. This is everything to correct. Make each fix a `fixup!` commit of the commit
> that it corrects. Never rewrite a commit. Touch nothing that is not named here, and say if a signature
> that others call has changed.
>
> **Behaviour.** {For each: where, what happens, how it was shown, what is wanted, the test to see fail
> first}
>
> **Tests, cuts and wording.** {list}
>
> **Left open on purpose:** {list, so that they are not fixed}

## Re-check

Goes to each correctness reviewer's original thread.

> The correction is `git diff {reviewed commit} {corrected commit}`. Read that diff and what it affects.
> Code that it did not touch is settled: reopen it only with new evidence. An empty list is a valid
> result.
>
> For each point: is it fixed, does its test fail without the fix, and is anything new broken?
> {Numbered: what was found, what was decided, what changed}
>
> **Deferred.** For each, answer yes or no with a reason: (1) Can this fail or give a wrong result in
> production through normal use or one common fault? (2) Would a later fix need a migration, an incompatible
> form or the loss of data? {For each: the finding, its rating and why}
>
> Report as in round one.

## Final review

The round-one brief for the whole final change, for a reviewer that has never seen it. Leave out the
emphasis, and replace the paragraph on what to check:

> Earlier reviewers found faults that were corrected. You are not given them, so that you look with fresh
> eyes. Check whatever you judge most likely to be wrong. As a floor, cover: {points}
