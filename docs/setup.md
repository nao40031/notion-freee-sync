# Host integration and setup

This candidate provides reusable workflow code and host adapters. The adopting project supplies project configuration, API credentials, the official approval surface, and deployment settings. Windows DPAPI storage, loopback callback handling, Gmail API notification transport, and a Windows Task Scheduler management script are included; they are opt-in host components and have not been used against a production account or task.

## 1. Prepare an isolated project

1. Copy `config.example.json` to a protected directory outside the Git checkout. Replace placeholders with the company's freee ID, four document/line data sources, relation names, Notion property names and types, local policy ID, allowed actions/properties, matching keys and invoice-draft mapping.
2. Store the shared SQLite file and sanitized logs beside the protected runtime configuration. Back up the SQLite file while no run is active. Do not copy production credentials or customer records into fixtures.
3. Use a dedicated Notion integration with only the required data sources shared, and a freee API credential limited to the read/write operations the host actually needs. Registered synchronization uses freee GET and Notion writes; first registration additionally requires freee POST.

## 2. Provide OAuth token storage

Construct `createOAuthTokenProvider` separately for Notion and freee. On Windows, `WindowsDpapiTokenStore` implements its store contract using CurrentUser DPAPI, a user-only protected credential directory, atomic encrypted-file replacement, and an exclusive cross-process lock. Choose a distinct `appName` and `profile` for each project/service. The adapter refuses non-Windows execution unless a test DPAPI adapter is injected. A lock that remains after a crash is never removed automatically; inspect and recover it explicitly.

The provider requires a store implementing:

- `load()` and `save(tokenRecord)` backed by a host-protected credential store;
- `withLock(async callback)`, a cross-process exclusive lock around refresh-token read/rotation. Re-read the token after acquiring the lock, as the provider does.

Do not put client secrets or token values in JSON configuration, command-line arguments, environment dumps, logs, SQLite audit records, or Git. `startLoopbackOAuthCallback` accepts only a loopback listener, generates a random state, validates state and single-use callback parameters, and returns the code without exchanging or logging it. The host then calls `exchangeCode({code,redirectUri})`; both authorization-code exchange and refresh occur under the store lock. A missing/invalid refresh token fails with a sanitized error and requires host-managed reauthorization. Provider-specific client registration and redirect URI registration remain host setup.

## 3. Configure and approve registered synchronization

Create the formal API ports and service from `src/formal-api-ports.mjs` and `src/formal-sync.mjs`, pointing `configPath` and `dbPath` to protected local files. Before first apply, the operator must review and approve the exact configured scope using the host's normal interactive authorization surface. Call the gate's policy-approval operation while holding its SQLite lease, then release in `finally`. The gate records the scope in the existing audit table; any company, database, action, property or batch-limit mismatch stops the run.

Use the same service for single-document and sequential batch sync. It fetches all plans before its first mutation, logs operation intent, performs the exact scoped Notion operation, GET-verifies it, and releases its lease. Use `recoverUnknown()` only for exact read-back reconciliation. It never replays a mutation.

## 4. First registration and invoice draft generation

For a first quotation or invoice registration, prepare an immutable request containing the company/partner/document identity, exact freee body, existing Notion header/line page IDs, data sources and property patches. The host must present this scope to the user and return a short-lived operation authorization through `approvalProvider`. Run `runFirstRegistration` with the same `createGateLedger` ledger, API ports, and a duplicate-check `preflight`. The function rechecks preflight after approval, writes the freee POST intent before POST, GET-verifies the result, and updates only the supplied existing Notion pages. If POST outcome is uncertain, stop and reconcile by a unique, identity-verified GET; never post again automatically.

For quote-to-invoice draft generation, map the draft header/line data sources, typed properties and source relations under `notion.invoiceDraft`. Use `createLedgerBackedInvoiceDraftRuntime` with the same formal Notion API port, ledger, freee GET port, and operation-scoped approval provider. A generation request ID must remain stable on resume. A conflicting payload under the same request ID is rejected.

## 5. Monitoring and recovery

Keep `src/local-monitor.mjs` events sanitized. The host's notification sink should alert only for failure or unknown, suppress duplicate alerts by event fingerprint, and never trigger a business operation. `createGmailApiNotifier` is an optional Gmail API `messages.send` transport that accepts a host OAuth token provider and explicit sender/recipient; configure a credential with only the `gmail.send` scope and keep OAuth client details/token store outside Git. The notifier sends no successful-run email and includes only sanitized operational fields. Logs and notification state stay outside Git. A notification error must be recorded separately and must not cause a business mutation retry.

If a process exits, inspect the ledger status and exact target via API GET before restarting. A live lease blocks a second run. A stale lease is reclaimed only when the same host can confirm the owner process has exited. An operation marked `started` or `unknown` remains blocked until exact read-back confirms one result; missing or multiple candidates require manual investigation.

## 6. Scheduled/manual one-shot entry

Create a host-owned JavaScript module outside this repository that exports `createSyncHost()` and returns the configured `service` and optional `emit` function. The host module loads local config, secure OAuth stores, real API ports, the persistent SQLite path, and the deployment-approved policy. Invoke the same one-shot entry manually or from the OS scheduler:

```sh
npm run run:sync -- --host-module /absolute/path/to/protected-host.mjs
```

The wrapper runs exactly once, emits sanitized start/completion/failure events, and exits nonzero on a failed run. It does not create or enable a schedule. The registered sync service acquires the SQLite single-writer lease, so overlapping scheduler/manual invocations fail closed. On Windows, `scripts/manage-windows-sync-task.ps1 -Mode plan` prints a proposed weekday schedule without creating a task. `-Mode register -Apply` registers it disabled; `-Mode resume -Apply` enables it, and `-Mode stop -Apply` stops/disables it. The script requires the project root and external host module path, runs only under the current interactive user, and refuses duplicate task names. Review the printed plan and task account before using `-Apply`. Keep scheduler registration, account, working directory, log retention and stop/restart procedure in the adopting project's operational runbook.

## 7. Rollout checks

Start with fake API transports and a new temporary SQLite file. Verify scope, inventory, totals/tax, relations, one mapped project, then a second distinct mapping, notification sink, restart and restore procedures. Before live rollout, separately review API app permissions, real Windows DPAPI behavior under the target account, callback registration/firewall availability, operator authorization, network access, task account, working directory, schedule, backup, alert destination and rollback. The isolated suite verifies the adapter contracts with fake DPAPI/API/scheduler-plan inputs; it does not certify a real Gmail send, real OAuth consent, or actual task registration.

## 8. Rebuild the Phase 2 Notion workspace

Use [notion-workspace.json](notion-workspace.json) as a reference definition. Its keys are logical names that map to your own data sources and properties. Use the seven core data sources and reuse the existing counterparty master if one is available. Resolve `{{FREEE_COMPANY_ID}}` and the tax profile before saving any production action. Capture the workspace's actual IDs and property mappings privately.

1. Create or identify the data sources first. Add ordinary properties and relations through the schema API or the Notion editor. Turn on the inverse sides of the existing task-to-project, quotation-line-to-quotation, and invoice-line-to-invoice relations. Check that source relation values are preserved and that each new inverse points to the right source. Add the date request and text result columns to the two document headers.
2. Add formulas after defining their dependencies. Replace formula placeholders with the mapped names or pick the corresponding variable from the editor. `current_page`, `trigger_page`, `triggered_date`, and `newHeader` represent native Notion tokens. Insert them using the editor. If the schema API cannot resolve an expression that dereferences a relation, save and validate it in Notion's formula editor. Keep editable inputs and synchronized numeric amounts in their respective properties. The `下書き` formulas display the draft calculation separately.
3. In Notion, build the three database automations. For each automation select the data source in `on`, then set the trigger and the actions in their listed order. Map person/page/date values with the native token controls and map numeric values with the formula control. For paired relations, select a page or use the native relation-returning formula, then verify an output page resolves to the same parent ID. Enable an automation only after reopening it and confirming all mappings and the output data source.
4. Build the five types of database button in the Notion editor. Save `register` and `sync` in both header data sources. Use the database's current page, the triggered time, and the newly created page tokens instead of fixed pages or dates. For project draft creation, save the order in the new header before changing the task's generation target. A task's automation uses that stored order to determine its line number.
5. Create the linked views in the existing project and document templates. Filter a project task view to the project relation and each detail view to its parent document relation. In a default template, check the filter on a newly-created test page to verify the self-reference resolves. Expose the draft actions in the project layout, the request and result fields near each document's details, and quote copy in the filtered synchronized-quotes view. The filtered view controls the supported path for copying. Users with access to the raw database may still see its button.
6. Start the private host in an observation or dry-run mode. Use a fresh cutover boundary if older request dates exist. Start with synthetic records and enable live operation only through the deployment's reviewed process. The example tax profile uses tax-exclusive pricing and truncation for line amounts and per-rate tax. Match those choices to the real account before accepting any calculated result.

The schema API can manage ordinary property types, relation definitions, many formulas, and view or layout settings where supported. The native UI is required for button actions and database automations. Record their ordered actions and token selections by reopening their saved settings. This JSON is a configuration reference and reviewable diff for manual setup. It does not apply changes to a workspace.

### Isolated acceptance and rollback

Use a separate test data source and mock freee transport. Verify a priced task, an unpriced task, zero versus empty inputs, and multiple tasks in a saved order. Confirm one header with the expected detail count; remove a detail in the fixture and confirm registration rejects the partial draft. Confirm quote-to-invoice source relations and independent editing, the following month's last day and direct-invoice source relations left empty. Verify one result per register request, no second POST for a registered or unresolved request, one-document sync, unchanged and failed outcomes, and request retention across a stopped worker. Check an existing scheduled and manual path with the original configuration.

For a live trial, first identify the exact two draft pages, partner, payloads, expected totals, and number candidates. Enable only the approved trial scope. To roll back, stop the separate button worker before hiding or disabling the new Notion buttons and automations. Retain draft/source relations, pending requests, approved snapshots and the writer ledger for reconciliation. Compare the existing scheduled task and registered-document operations against their baseline. Never re-send an operation whose outcome is unknown.
