# n8n-hubspot-workflow-synthetic-canary-health-tester

An automated, daily synthetic canary health-testing pipeline for **n8n** and **HubSpot CRM**. It injects isolated `zzz_TEST_` canary contacts into critical HubSpot lead-routing and SLA workflows, polls contact property mutations and associated SLA task creation within a 60-second observation window, evaluates `PASS` / `FAIL` assertions with clear diagnostics, and purges synthetic test records so sales pipelines, rep queues, and CRM reporting stay clean.

```text
Daily Schedule / Manual / Webhook Trigger
   └─► Normalize Canary Config (zzz_TEST_ prefix · 60s window · expected properties & SLA task rule)
         └─► Create Canary Contact (POST /crm/v3/objects/contacts)
               └─► Wait Poll Interval
                     ├─► Poll Canary Contact (GET /crm/v3/objects/contacts/{id})
                     └─► Get Associated Task IDs (GET /crm/v4/objects/contacts/{id}/associations/tasks)
                           └─► Extract Task IDs ─► Poll Canary Tasks (GET /crm/v3/objects/tasks/{taskId})
                                                   └─► Evaluate Health & Build Cleanup
                                                         └─► Explode Cleanup Actions ─► Split Cleanup Batches ─► Purge Canary Record (DELETE)
```

Safe by default. Every run generates an isolated `zzz_TEST_` contact with a non-routable `@example.invalid` address and `CANARY_HEALTH_CHECK` seed metadata, defaults to a `60s` observation window (`poll_interval_seconds: 10`), and enables automatic post-run cleanup (`cleanup_enabled: true`) so synthetic test contacts and tasks are removed after evaluation.

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [HubSpot Workflow & Guardrail Setup](#hubspot-workflow--guardrail-setup)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Health Assertions, Reporting & Cleanup Behavior](#health-assertions-reporting--cleanup-behavior)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [Disclaimer & Liability Limitation](#️-disclaimer--liability-limitation)
- [License](#license)

## Why This Design

| Problem in CRM Lead Routing & SLA Monitoring | How This Engine Handles It |
| :--- | :--- |
| **Silent workflow breakage or stale SLA tasks** | Injects a live synthetic contact on a daily schedule (or on demand) and verifies both expected contact property mutations and associated SLA task creation within a 60-second window. |
| **Synthetic test records polluting CRM reports & queues** | Prefixes canary records with `zzz_TEST_`, uses `@example.invalid` addresses, tags `lead_source: "CANARY_HEALTH_CHECK"`, and purges created tasks and contacts when `cleanup_enabled` is `true`. |
| **Orphaned tasks or partial cleanup after errors** | Queries v4 associations (`contacts/{id}/associations/tasks`), deduplicates task IDs, and runs sequential `DELETE` calls (`batchSize: 1`) with `continueOnFail: true` so one failed delete does not block the rest. |
| **Unclear root causes when a check fails** | Separately evaluates each expected property mutation and the associated SLA task check, producing structured `checks` objects alongside a human-readable `markdown_report`. |
| **Inconsistent or unparameterized test payloads** | Centralizes defaults and overrides in **Normalize Canary Config**, supporting `Daily Schedule Trigger`, `Manual Trigger`, and `Webhook Trigger` (`POST /webhook/hubspot-canary-health-tester`). |

## Architecture & Node Breakdown

![Workflow Overview](assets/workflow-overview.png)

```mermaid
flowchart TD
    T1["Daily Schedule Trigger"] --> NC["Normalize Canary Config"]
    T2["Manual Trigger"] --> NC
    T3["Webhook Trigger"] --> NC
    NC --> CC["Create Canary Contact: POST /crm/v3/objects/contacts"]
    CC --> WP["Wait Poll Interval"]
    WP --> PC["Poll Canary Contact: GET /crm/v3/objects/contacts/{id}"]
    WP --> GT["Get Associated Task IDs: GET /crm/v4/objects/contacts/{id}/associations/tasks"]
    GT --> ET["Extract Task IDs"]
    ET --> PT["Poll Canary Tasks: GET /crm/v3/objects/tasks/{taskId}"]
    PC --> EH["Evaluate Health & Build Cleanup"]
    PT --> EH
    EH --> EC["Explode Cleanup Actions"]
    EC --> SC["Split Cleanup Batches"]
    SC --> PR["Purge Canary Record: DELETE"]
    PR --> SC
    SC --> FR["Final Canary Health Output"]
```

The workflow in `workflow.json` contains **16 nodes** (3 sticky notes, 3 triggers, 4 Code nodes, 1 Wait node, 1 SplitInBatches node, and 4 HTTP Request nodes) using core n8n nodes and `hubspotAppToken` authentication (`YOUR_HUBSPOT_CREDENTIAL`):

1. **Triggers (`Daily Schedule Trigger`, `Manual Trigger`, `Webhook Trigger`):**
   - `Daily Schedule Trigger` runs every 24 hours for continuous SLA and routing health monitoring.
   - `Manual Trigger` lets operators run ad-hoc checks directly inside the n8n editor.
   - `Webhook Trigger` exposes `POST /webhook/hubspot-canary-health-tester` for CI/CD smoke checks or external orchestration.
2. **Configuration & Canary Injection (`Normalize Canary Config`, `Create Canary Contact`):**
   - `Normalize Canary Config` builds a unique timestamped slug (`zzz_TEST_canary_<timestamp>`), assigns `<slug>@example.invalid`, enforces safe bounds on `max_wait_seconds` and `poll_interval_seconds`, and sets default `expected_properties`, `expected_task_subject_contains`, and `seed_properties`.
   - `Create Canary Contact` calls `POST https://api.hubapi.com/crm/v3/objects/contacts` with `email`, `firstname`, `lastname`, and `seed_properties` so your target HubSpot lead-routing and SLA workflow enrolls the contact.
3. **Verification Polling (`Wait Poll Interval`, `Poll Canary Contact`, `Get Associated Task IDs`, `Extract Task IDs`, `Poll Canary Tasks`):**
   - `Wait Poll Interval` pauses for `poll_interval_seconds` (default `10s`) after contact creation.
   - `Poll Canary Contact` reads the contact record via `GET /crm/v3/objects/contacts/{contactId}` to inspect mutated properties.
   - `Get Associated Task IDs` calls `GET /crm/v4/objects/contacts/{contactId}/associations/tasks`, `Extract Task IDs` deduplicates IDs, and `Poll Canary Tasks` fetches `hs_task_subject`, `hs_task_body`, and `hs_task_status` via `GET /crm/v3/objects/tasks/{taskId}`.
4. **Evaluation & Synthetic Record Purge (`Evaluate Health & Build Cleanup`, `Explode Cleanup Actions`, `Split Cleanup Batches`, `Purge Canary Record`, `Final Canary Health Output`):**
   - `Evaluate Health & Build Cleanup` validates every key-value pair in `expected_properties` and checks whether at least one associated task matches `expected_task_subject_contains` (case-insensitive). It outputs `status` (`PASS` or `FAIL`), `checks`, `failed_count`, `cleanup_actions`, and `markdown_report`.
   - `Explode Cleanup Actions`, `Split Cleanup Batches`, and `Purge Canary Record` delete associated tasks first and then the canary contact via `DELETE` when `cleanup_enabled` is `true`.
   - `Final Canary Health Output` merges the evaluation report with `purged_count` and `purge_errors`.

## Prerequisites & Required Scopes / Credentials

- **n8n 1.x or later** (self-hosted or cloud) with core n8n nodes (`scheduleTrigger`, `manualTrigger`, `webhook`, `code`, `wait`, `splitInBatches`, `httpRequest`, `stickyNote`).
- **HubSpot Private App Credential (`YOUR_HUBSPOT_CREDENTIAL` / `YOUR_HUBSPOT_CREDENTIAL_ID`):** Configured in n8n as a **HubSpot App Token** credential with the following scopes:
  - `crm.objects.contacts.read`
  - `crm.objects.contacts.write`
  - `crm.objects.tasks.read`
  - `crm.objects.tasks.write`
- **Target HubSpot Workflow:** A workflow in your test/staging or monitored portal that triggers on contact creation/enrollment, updates expected properties (such as `hs_lead_status` and `lifecyclestage`), and creates a Task associated with the contact (for example, with `"SLA"` in the task subject).

## HubSpot Workflow & Guardrail Setup

Before running this canary tester against any portal, verify these safeguards:

- **Suppression / Exclusion Filters:** Exclude `zzz_TEST_`, `@example.invalid`, or `lead_source = CANARY_HEALTH_CHECK` from external marketing emails, live customer/rep Slack notifications, or billing/provisioning webhooks so synthetic runs do not cause external noise.
- **Timing Alignment:** Ensure `max_wait_seconds` (default `60`) and `poll_interval_seconds` (default `10`) match how quickly your HubSpot workflow executes property updates and task creation after contact creation.
- **Cleanup Policy:** Keep `cleanup_enabled: true` for standard daily runs so synthetic contacts and tasks do not accumulate in your CRM. Set `cleanup_enabled: false` only when debugging a failing canary run and inspecting the live record in HubSpot.

## Quick Start & Staged Go-Live Steps

| Step | Action / Payload | What Happens |
| :--- | :--- | :--- |
| **1. Import & Bind Credential** | Import `workflow.json` and assign `YOUR_HUBSPOT_CREDENTIAL` to the HubSpot HTTP nodes | Workflow loads inactive (`templateCredsSetupCompleted: false`) ready for credential binding. |
| **2. Test in Sandbox / Staging First** | Run `Manual Trigger` in a non-production HubSpot portal (`cleanup_enabled: true`) | Creates a `zzz_TEST_` contact, polls properties and tasks, evaluates `PASS`/`FAIL`, and deletes test records. |
| **3. Configure Expected Assertions** | Pass custom `expected_properties` and `expected_task_subject_contains` via `Manual Trigger` or `Webhook Trigger` | Aligns property checks and SLA task subject matching with your specific routing workflow. |
| **4. Verify Cleanup & Reporting** | Inspect `status`, `checks`, `purged_count`, `purge_errors`, and `markdown_report` | Confirms zero leftover `zzz_TEST_` contacts or tasks and clear failure diagnostics when an assertion fails. |
| **5. Enable Daily Schedule** | Activate `Daily Schedule Trigger` once validated | Runs automated daily health checks and emits `PASS` / `FAIL` reports. |

Example webhook or manual input payload:

```json
{
  "canary_prefix": "zzz_TEST_",
  "max_wait_seconds": 60,
  "poll_interval_seconds": 10,
  "cleanup_enabled": true,
  "expected_properties": {
    "hs_lead_status": "ATTEMPTED_TO_CONTACT",
    "lifecyclestage": "lead"
  },
  "expected_task_subject_contains": "SLA",
  "seed_properties": {
    "company": "zzz_TEST_Synthetic_Co",
    "lead_source": "CANARY_HEALTH_CHECK"
  }
}
```

## Configuration / Environment Variables & Parameters

| Parameter / Env Var | Default | Behavior |
| :--- | :--- | :--- |
| `canary_prefix` / `CANARY_PREFIX` | `"zzz_TEST_"` | Prefix applied to synthetic canary contact names, company name, and email local-part. |
| `canary_email` | `"<prefix>canary_<timestamp>@example.invalid"` | Optional custom synthetic email address; defaults to a unique non-routable `@example.invalid` address per run. |
| `max_wait_seconds` / `MAX_WAIT_SECONDS` | `60` | Observation window in seconds (enforced minimum `10`). |
| `poll_interval_seconds` / `POLL_INTERVAL_SECONDS` | `10` | Delay in seconds before polling contact properties and tasks (clamped between `5` and `max_wait_seconds`). |
| `cleanup_enabled` / `CLEANUP_ENABLED` | `true` | When `true`, queues `DELETE` requests for associated tasks and the canary contact after evaluation. |
| `expected_properties` | `{"hs_lead_status": "ATTEMPTED_TO_CONTACT", "lifecyclestage": "lead"}` | Map of HubSpot contact property names to expected string values after workflow execution. |
| `expected_task_subject_contains` | `"SLA"` | Case-insensitive substring that at least one associated task's subject or body must contain. |
| `seed_properties` | `{"company": "zzz_TEST_Synthetic_Co", "lead_source": "CANARY_HEALTH_CHECK"}` | Additional contact properties written during initial canary contact creation. |
| `N8N_WEBHOOK_URL` | `"https://your-n8n-instance.example/webhook/hubspot-canary-health-tester"` | Example webhook URL documented in `.env.example`. |

## Health Assertions, Reporting & Cleanup Behavior

- **Property Mutation Checks:** For each entry in `expected_properties`, the evaluator compares the polled contact property value against the expected string value. Missing (`undefined` or `null`) or mismatched values mark that check `FAIL` with an explicit reason (`expected "..." but found "..."`).
- **Associated SLA Task Check:** Requires at least one associated task (`taskIds.length > 0`) and, when `expected_task_subject_contains` is non-empty, at least one task whose `hs_task_subject` or `hs_task_body` includes that substring (case-insensitive).
- **Overall Status:** `status` is `"PASS"` only when every property assertion and the task assertion pass; otherwise `status` is `"FAIL"` with `failed_count` indicating how many assertions failed.
- **Cleanup Ordering & Audit:** When `cleanup_enabled` is `true`, associated task IDs are queued before the contact ID (`tasks/{taskId}` then `contacts/{contactId}`), executed sequentially via `Split Cleanup Batches`, and summarized via `purged_count` and `purge_errors`.

## Error Handling, Rate Limits & Edge Cases

- **Resilient Polling & Purge Calls:** `Poll Canary Contact`, `Get Associated Task IDs`, `Poll Canary Tasks`, and `Purge Canary Record` set `continueOnFail: true` so API errors or missing records are recorded in output fields rather than aborting evaluation or remaining cleanup steps.
- **Deduplicated Task Associations:** `Extract Task IDs` normalizes `toObjectId` / `id` values and deduplicates them with `Set` so duplicate association edges do not trigger redundant task reads or duplicate delete attempts.
- **Throttled Sequential Deletes:** `Split Cleanup Batches` uses `batchSize: 1` to space out `DELETE` calls and avoid burst spikes against HubSpot APIs.
- **Config Bounds Normalization:** `Normalize Canary Config` coerces numeric wait/poll inputs safely and prevents invalid or negative wait intervals.

## Troubleshooting

| Symptom | Cause / Fix |
| :--- | :--- |
| `status` is `FAIL` on `associated_sla_task` | Confirm your HubSpot workflow creates a Task associated to the contact within the wait window and includes `expected_task_subject_contains` (such as `"SLA"`) in the task subject or body. |
| `status` is `FAIL` on an expected contact property | Verify the HubSpot workflow enrollment criteria match the created contact and check the contact's property history to see if the mutation happened or used a different value. |
| `Create Canary Contact` returns `401` or `403` | Check that `YOUR_HUBSPOT_CREDENTIAL` is attached and has `crm.objects.contacts.read`, `crm.objects.contacts.write`, `crm.objects.tasks.read`, and `crm.objects.tasks.write` scopes. |
| Canary tasks or contacts remain after execution | Ensure `cleanup_enabled` is `true` and inspect `purge_errors` in `Final Canary Health Output` for HTTP status codes or permission issues. |
| Webhook trigger does not pick up JSON body | Send a `POST` request with `Content-Type: application/json` to `/webhook/hubspot-canary-health-tester`; `Normalize Canary Config` reads `$input.first().json.body \|\| $input.first().json`. |

## Repository Layout

```text
n8n-hubspot-workflow-synthetic-canary-health-tester/
├── workflow.json
├── README.md
├── DISCLAIMER.md
├── LICENSE
├── CHANGELOG.md
├── .env.example
├── .gitignore
└── examples/
    └── sample-output.md
```

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  
- Contact: [robin@dhrobinsystems.com](mailto:robin@dhrobinsystems.com)

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-workflow-synthetic-canary-health-tester`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
