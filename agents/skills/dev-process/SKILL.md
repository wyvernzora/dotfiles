---
name: dev-process
description: Coordinate separate builders and reviewers from a development brief through verification and landing. Use when the project's AGENTS.md names dev-process or the owner requests work with builders and reviewers. Skip ordinary small edits.
---

Before starting, follow the project overlay link in the project's `AGENTS.md`. If no overlay is linked, settle each item in [What an overlay defines](#what-an-overlay-defines) with the owner first.

# Development and review process

How one orchestrating agent takes changes from a brief to a landed commit, with builders and
reviewers as separate agents. This file holds what is true for every project. A project adds an
overlay that fills in the blanks listed [at the end](#what-an-overlay-defines) and may tighten or
relax a rule by naming it. [severity.md](severity.md) rates findings. [briefs.md](briefs.md) holds
the texts that the agents get.

## Roles

- **Owner.** Decides product direction and whatever the overlay reserves. Not asked to rate findings.
- **Orchestrator.** Writes briefs, rates findings, folds and verifies commits, keeps the ledger, runs
  the full check and lands. It does not build, so that one thread keeps the whole picture.
- **Builder.** Builds one change in its own worktree and corrects it later in the same thread.
- **Two correctness reviewers, from different model families.** They keep finding different defects,
  in late rounds too, so neither replaces the other.
- **Lean reviewer.** Looks only for what the change could do without.

Delegates start no delegates, and never push or rebase. Reviewers change no tracked file.

## One change, from brief to landing

1. **Brief.** Settle the open design questions first. The brief says what is decided, what to build,
   what to leave alone and what to report. A builder that cannot build a point as written stops on
   that point and says so.
2. **Build.** The builder commits in reviewable steps, one topic each, and gates every commit on the
   focused checks. It runs no full check. It changes no stored or public form that the brief does not
   name.
3. **Verify the artifact, not the report.** Look at the commits and the tree. Run the focused checks
   on every commit, since each one may later be reverted or bisected.
4. **Round one.** All three reviewers read the same commit at the same time, and none sees another's
   findings. Both correctness reviewers cover everything; each gets a different emphasis.
5. **Triage.** Once all three are back, rate every finding by [severity.md](severity.md). Critical and
   Blocking are fixed before landing. If there are none, go to step 8.
6. **One correction.** Send the original builder everything to fix in one batch, as `fixup!` commits.
   Cheap Defer findings and lean cuts ride along, but never cause a correction by themselves. Fold
   the fixups and prove that the folded tree equals the tree that came back.
7. **Re-check.** Both correctness reviewers, in their original threads, read the correction's diff and
   run focused tests: is each defect fixed, and is anything new broken? Code that the correction did
   not touch is settled and is reopened only with new evidence. The lean reviewer joins only if the
   correction added code of substance.
8. **Confirm the deferrals.** Ask the reviewer that raised each Defer finding the two questions in
   [severity.md](severity.md#lowering-a-rating). Ask them along with the re-check if there is one.
9. **Final review, for a high-risk change.** One reviewer that has not seen the change reads all of
   it, without the earlier findings. Alternate the model family. It may run beside step 10. If
   something must be fixed, repeat steps 6, 7 and 10.
10. **Full check, once, on the exact tree that lands.** A changed tree needs a new one, unless only
    documentation, comments or the ledger changed.
11. **Land** in the way the overlay allows, with the ledger entries in the same change. Without
    authority to land, stop at "ready to land".

## When a correction fails

- **Before the second correction, write down a challenge to the premise.** Does the design itself
  produce these failures? Is there a simpler design, or something to delete? Prefer deletion.
- **After two failed corrections, stop that change and ask the owner,** with the premise, the options
  and a recommendation. Other work goes on.
- **If the owner is away,** apply the recommendation once and report it as unconfirmed. If that fails
  too, hold the change until the owner answers.
- A substantial redesign always goes to the owner.

## Rules that hold throughout

- **No findings is a valid result.** Say so in every review brief, or late rounds invent some.
- **Reviewers state facts, the orchestrator rates them.** A reviewer's own rating tends to be accepted
  unexamined. It gives the trigger and the effect instead, and checks the rating of what is deferred.
- **The orchestrator's own edits.** Documentation, comments, ledger entries and commit messages need no
  review. A change to behaviour or to a test's assertion goes into the next re-check, or gets one.
- **Tests.** A new test counts once it has been seen failing by its own assertion, either before the
  behaviour exists or with the behaviour broken. A mutant that does not build proves nothing.
- **A red full check never counts.** Rerun the failed test alone to diagnose it. If it also fails on
  the base, or fails only under load, record that in the ledger. Landing still needs one green full
  check of the exact tree, wherever it runs.
- **A refusal is relayed to the owner as stated.** If a reviewer declines part of a review, name that
  part to the owner. Never reword a brief to get it past the reviewer.
- **Tracked text stands alone.** Code, commit messages and ledger entries name no brief, review round,
  step or untracked file.

## Several changes at once

- **Start a dependent change when its dependency enters review,** not when it lands. Send the
  dependent's builder each correction of the dependency as a diff.
- When a change enters review, look at once for the next one to start, and ask early for missing
  design.
- Land in dependency order. Independent changes that are ready may land together, with one full check
  on the combined tree. High-risk changes land alone unless they depend on each other.

## Unattended work

- A question with a checked recommendation is not a blocker. Act on the recommendation and report it
  as unconfirmed. This never covers destructive or outward-facing actions that the overlay does not
  allow.
- Keep an untracked operational log: each launch, report, rating with its reason, correction, check
  and landing, with times read from the clock. It must be enough for a new session to continue.

## What an overlay defines

| Blank         | What to fill in                                                                  |
| ------------- | -------------------------------------------------------------------------------- |
| Agents        | Model and launch tool for each role; how to continue an agent's thread           |
| Checks        | Focused gate for each commit; full check; environment that delegates need        |
| Severity      | The project's examples of Severe and Major; conditions production does not have  |
| High risk     | Which changes get a final review                                                 |
| Ledger        | Path and form of an entry                                                        |
| Landing       | Branch, pull request or direct; who may push; what happens after                 |
| Capacity      | Builders at once; depth of unlanded changes under a builder                      |
| Design source | Who settles design questions before the owner is asked                           |
| Exceptions    | Each core rule that is tightened or relaxed, with the reason and when it expires |
