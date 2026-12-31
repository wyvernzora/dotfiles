# n8n notes

- Node creator grouping merges a trigger into an action node only when the trigger's internal `name` normalized by `.replace('Trigger', '')` exactly equals the action node's internal `name`. Display names are not enough. Example: `takuhaiCrawlerV2Trigger` groups under `takuhaiCrawlerV2`; changing only `displayName` leaves separate rows.
- The parent action node must also generate at least one action. For custom nodes, give the action node real `resource` + `operation` properties and set the operation option's `action` label, matching n8n's app/action pattern.
- Keep trigger/action pairs as separate node classes unless there is a concrete reason to fight n8n's metadata model. Trigger nodes want `group: ['trigger']`, `polling: true`, `inputs: []`, and `poll(...)`; action nodes want `group: ['transform']`, `inputs: ['main']`, and either `execute(...)` or declarative routing.
- If a node has exactly one action but should appear as an app-style parent, still define `resource` and `operation`. `operationsCategory` ignores nodes with `resource`, so the action must come from the resource/operation pairing.
- `displayName` controls what humans see; `name` is the workflow type key. Changing `name` can break saved workflows but is sometimes the fastest way to bust stale node-creator grouping/cached metadata during testing.
- For declarative HTTP action nodes, `requestDefaults` plus per-property `routing.send` is enough for one straightforward request. Use `execute(...)` only when the node needs per-item branching, response reshaping, conflict handling, or multiple HTTP calls.
- Polling triggers should return `null` when there is no work. Returning an empty item wakes downstream nodes for nothing.
- Node-local poll state belongs in `this.getWorkflowStaticData('node')`. Keep the emitted item shaped for the next node instead of leaking cursor bookkeeping unless downstream needs it.
- Community-node packages need `package.json` `keywords` including `n8n-community-node-package`, an `n8n.nodes` list pointing at compiled `dist/**/*.node.js`, and any credentials in `n8n.credentials`.
- `tsc` does not copy `file:` icons. Copy the icon next to each compiled node file and into `dist/credentials/` if credentials also use `icon: 'file:...'`.
- Validate custom nodes with both `corepack pnpm typecheck` and `corepack pnpm build`; the build catches emitted package shape and asset-copy problems that typecheck alone misses.
- A deployed custom-node package under `N8N_CUSTOM_EXTENSIONS` should contain `package.json` plus `dist/`, not just loose compiled node files.
- Do not leave backup copies of custom-node packages inside `N8N_CUSTOM_EXTENSIONS`; n8n scans sibling package directories there, so `n8n-nodes-foo.prev-*` can load as a second copy with identical display names. Move backups outside the scan root or dot-prefix/disable them.
