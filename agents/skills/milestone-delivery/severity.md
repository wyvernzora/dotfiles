# Rating a finding

One question: **what happens if this lands unfixed?** Answer it for whoever acts on the result next:
a user, an operator, a caller, or the reader of a document. How important an issue feels is not an
argument.

The manager receiving the work rates. A reviewer supplies the two facts that a rating needs: the **trigger** (every
condition that must hold) and the **effect** (what the next user of the result sees or loses).

## Impact

- **Severe.** The harm is **irreversible** (data lost, a secret exposed, a real action taken) or
  **silent** (someone acts on a wrong result that looks right, and nothing on the normal path reports
  it).
- **Major.** Something fails or goes wrong, and whoever is affected finds out. Complete this sentence:
  "_someone_ cannot _do something_ because _defect_, and instead _wrong outcome_."
- **Minor.** What they were doing still succeeds. The cost is a nuisance or comes later, and you can
  name it: a misleading text, slowness, a failure that passes by itself or on a retry, a gap in the
  tests.

Rate what grows by where it ends: a leak that ends the process is Major. If you can name no cost at
all, drop the finding. A missing or weak test is Minor and Ordinary.

## Likelihood

Rate the whole trigger, not its most likely part. Follow the effect to the harm: every further
condition on the way there belongs to the trigger.

- **Ordinary.** Normal use with supported settings. Nothing has to go wrong.
- **Occasional.** Production does it now and then: a restart, a timeout, a lost reply, a slow
  dependency, or normal events that overlap. A race is Occasional, however narrow its window.
- **Rare.** Production can do it, but only by two independent faults together, at an extreme size
  or load, or through a single event or input that hardly ever occurs.
- **Absent.** Production cannot do it today. It takes a test harness, direct write access to the
  database, or a caller that neither exists nor is planned.

If you are unsure between two levels, take the more likely one. What an attacker can reach and would
gain from is Ordinary.

## Rating

|            | Ordinary     | Occasional   | Rare         | Absent    |
| ---------- | ------------ | ------------ | ------------ | --------- |
| **Severe** | **Critical** | **Critical** | **Blocking** | Defer     |
| **Major**  | **Blocking** | **Blocking** | Defer        | Defer     |
| **Minor**  | Defer        | Defer        | Advisory     | _dropped_ |

**One-way door: at least Blocking, in any cell.** If a later fix would need a migration, an
incompatible change to a stored or public form, or the loss of data, fix the defect before it lands.
This holds even if nothing is deployed yet. It applies to defects, not to a form that could merely be
nicer.

| Rating       | In a change under review            | In code that has landed          |
| ------------ | ----------------------------------- | -------------------------------- |
| **Critical** | Fix before landing                  | Fix before anything else lands   |
| **Blocking** | Fix before landing                  | Prioritize the next repair order |
| **Defer**    | Ledger, or fix along if cheap       | Ledger; fixed in batches by area |
| **Advisory** | Fix if it is one line, or forget it | Forget it                        |

A ledger entry says what happens, when it bites and what a fix would be. For an Absent trigger it also
names what would make it present, and the change that brings that about rates the finding again.

## Lowering a rating

When a finding is deferred, tell the reviewer that raised it the rating and the reason, and ask:

1. Can this fail or give a wrong result in production through normal use or one common fault?
2. Would a later fix need a migration, an incompatible form or the loss of data?

Reassess any new evidence against the table. If the reporter and manager agree, record the
decision. Otherwise check the disputed trigger or effect with the other correctness lineages.
Record the evidence and decision. If still unresolved, hold the change
and escalate one level. Reopen settled findings only on relevant changes or new evidence.
