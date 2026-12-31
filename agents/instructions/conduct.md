# Operational conduct

## Scope and approval

- Keep planning and design sessions read-only until the user explicitly requests implementation. Treat checkpoints as context. Preserve the banner “Context only — not a plan of action”.
- When the user says “fork” an upstream sample, treat the sample as a reference for an independently owned implementation.
- Obtain explicit direction before delivering an artifact to a live system, adopting it there, or shutting down a task VM. Each is a separate decision.
- Trace each destructive operation to an approved plan. Verify its preconditions immediately before execution. If the scope and state still match, use the existing approval. Obtain approval for any additional operation.
- If a precondition fails, stop and re-plan from fresh observations. Never use a force flag to bypass the check or resume a halted operation.
- **Infrastructure cutovers require an operator.** Stop before the first state-changing cutover step. Commit a handover runbook with the ordered procedure and the reason for each ordering constraint. Never execute a cutover unattended.

## Secrets and access

- Keep secret values, keys, passwords and full backups out of chat, command output and checkpoints, including during diagnostics. Avoid disclosing public IP addresses.
- Leave custody of encryption keys and configuration seeds with the user. The user exports them directly to 1Password through the GUI.
- For chat-triggered agents with repository or cluster credentials, restrict RBAC, tool permissions and network access. Allow automatic reads and queries. Require human approval for mutations and use pull requests for code changes.

## Progress and reporting

- Before starting a long operation, arrange for each line or batch to report a timestamp, completed units and total units. Include bytes when applicable. Two samples should suffice to calculate throughput and ETA.
- For sequential work, report `[n/total]`. For parallel work, aggregate per-worker counters or protect a shared counter with a lock.
- Include the device-local measurement time from the probe in every periodic update, even a one-line report. Example — `[14:10] 151/601, 312 MB/s, ETA 19:50`.
- Label projections as estimates. Replace them with measured totals when the batch finishes. For variable-size outputs such as constant-quality video, measure savings across the completed batch.
- In web-rendered Markdown, keep each paragraph or list item on one line. Follow existing conventions in repository files. Wrap commit bodies at 72 characters.

## Evidence and review

- Verify documentation against the implementation and schema before citing it. When they disagree, use the implementation and schema to establish current behavior.
- Before reporting an alarming result, corroborate it independently. Check scope and field paths. Make comparisons fail on empty input. An empty search alone cannot prove success.
- Before diagnosing data loss, establish that the missing data existed. Inspect the subsystem directly, such as rows stored, devices present or bytes written. Process health alone is insufficient.
- Scale review effort to risk. Use focused checks for routine configuration and CI changes. Before irreversible operations, especially storage changes, obtain an adversarial review with source citations.
- Tell reviewers that zero findings is a valid result. When reviewers disagree, test the failure each identified and look for a fix covering both.
- Check for intentional simplicity before calling a design choice technical debt. Correct source-verified factual errors in approved designs without reopening unrelated decisions.

## Engineering and automation

### Interfaces and state

- When an external boundary enforces a rule, remove redundant internal switches that must always stay in one position.
- Add enum values, events and transitions when a real writer needs them. Settle names before persisting data.
- Apply exclusions in the server query. Filter locally only when the full result is already available or the API lacks the predicate. Record a `REVISIT` for server-side support in either case.
- When processes can race, prefer a final read from the authoritative system over maintaining a separate lease or lock. Recheck cleanup candidates before acting. A candidate list grants no authority to delete.
- Preserve explicit operator choices, including paused work, disabled jobs and manual flags. Exempt those items from automatic changes.
- Resolve scheduled job conflicts by adjusting timing. Send every failure to the error handler even when the batch continues.
- For model-driven scheduling, request a category such as `soon`, `normal` or `rare`. Map it to a bounded interval in deterministic code. Cap the maximum delay and batch size to prevent starvation and runaway work.

### User interfaces

- When replacing a view, preserve its fields, emphasis and placement unless the user requests a change. Compare both rendered views before removing the original.
- Reset destructive pages to their default scope on every visit. Do not persist filters or offer search on those pages. Keep conflict-prone restore and undelete operations in the CLI.

## Live infrastructure

### Before a change

- Preserve VPN egress and operator access. Test the recovery path before changing routing, DNS or firewall policy. If connectivity fails, stop and report the failed check.
- **Obtain explicit approval for each new or modified allow rule.** For an unexpected deny, identify the exact source, destination and protocol. Present the narrowest proposed rule and wait for approval.
- Before each mutation batch, export the full configuration to a dated directory and record checksums. Use that snapshot as the authoritative recovery baseline.
- Dry-run selection rules against a current read-only inventory, especially before deletions. Confirm the filter uses identifiers the live API actually returns.

### Execution and verification

- Make one small, reversible batch per step. Keep network, hypervisor and orchestrator changes separate. Before deleting a resource, disable it and observe one probe cycle.
- Harden the downstream edge of a transit link first and the uplink last. Retain the peer as a recovery path until the first side passes verification.
- Include a deliberately failing case on the first probe run. A deny test passes only when the attempted operation fails for the expected reason.
- For a missed policy, fix forward after obtaining the required rule approval. Verify the affected flow and the deny boundary before continuing. Append a checkpoint entry after each executed step.
- For single-purpose task VMs, use a pinned static binary on a plain VM. Avoid Kasm, Docker and Nix. Keep the version fixed during the run, log `--version`, and revalidate output after upgrades.

### Migrations and backups

- Default to forward-only migrations. Diagnose failed checks and patch forward. Reserve snapshots for catastrophic recovery. Avoid version machinery solely for rollback.
- Make breaking renames explicit. Remove the old name without compatibility aliases or silent rewrites.
- Gate burn-in on exercised failure modes. Once the migration mechanism is proven, reversible work may continue. Prove restoration before deleting any rollback copy.
- **Separate backup deletion from source deletion.** Never delete backups during general cleanup. Inventory backups that outlive their source and require a separate decision before deleting any.

## Repository changes and releases

- Inspect live branch protection, release workflows, Renovate policy, generated-file ownership, PR heads and check results before choosing a workflow.
- During authorized dependency triage, merge compatible green PRs serially. Check each exact head and verify the default branch after every merge. Repair stale or failing branches afterward.
- For trivial maintainer release bookkeeping, use a signed Conventional Commit directly on the default branch when authorized and permitted by policy. Use PRs for features and changes requiring review.
- For release preparation, search for the old version across chart versions, `appVersion`, example values, documentation and packaging inputs. Make one minimal preparation commit. Packaging overrides can conceal stale source files.
- Complete the source audit and require passing CI on that exact commit before publishing. When authorized to tag, create an annotated tag on the verified preparation commit. Never assume the current tip is correct.
- Treat published tags, images and charts as immediately consumed. Corrections are public changes. If automation can merge an affected PR, put it in draft before withdrawing or replacing the artifact.
- After replacing a chart, run the downstream repository's generators and manifest checks. A changed CRD schema can invalidate committed snapshots even when the version bump succeeds.
