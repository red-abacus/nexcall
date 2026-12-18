# NexCall decision log

This directory is the canonical record of consequential project decisions across the parent,
API, web and mobile repositories. Plans describe implementation work; handoffs describe client
contracts. Both link back here for current decision status.

## Records

- [PLAT-021 Direct two-pod upgrade](2026-12-18-api-scaling.md#plat-021-direct-two-pod-upgrade)
  removes the installed replica prerequisite and retains manual standalone
  recovery. Verified locally, deployment pending.

- [PLAT-020 Incoming call eligibility](2026-12-18-api-scaling.md#plat-020-incoming-call-eligibility)
  requires active tenant and campaign membership for dialing and an incoming
  subscription for socket availability. Implemented locally, deployment pending.

- [PLAT-019 API release review](2026-12-18-api-scaling.md#plat-019-api-release-review)
  records the retired notification POSTs, bounded operator presence lookups,
  dedicated renewals and the original rollout prerequisite superseded by PLAT-021.

- [PLAT-018 Local API implementation](2026-12-18-api-scaling.md#plat-018-local-api-implementation)
  records two-replica production values, Hazelcast notifications and removal of
  live monitoring from the API. The GKE pool can grow from three to six nodes
  for surge capacity. No deployment or client changes.

- [PLAT-017 Two-pod trial in unused production](2026-12-18-api-scaling.md#plat-017-two-pod-trial-in-unused-production)
  retains Community Edition and the current MySQL pod. Network changes and managed
  MySQL are deferred. The [execution plan](../../apps/api/docs/superpowers/plans/2026-12-18-api-scaling.md)
  moves operational validation to after deployment. The rollout is pending.

- [PLAT-016 Release without live listening](2026-12-18-api-scaling.md#plat-016-release-without-live-listening)
  keeps the [PLAT-015 two-pod target](2026-12-18-api-scaling.md#plat-015-two-production-api-pods-with-hazelcast),
  Hazelcast, direct calling and recording. Live monitoring is deferred. PLAT-018 implements
  local WebSocket delivery from shared events. Managed MySQL remains deferred.
  Production was observed at one API pod.
- [PLAT-012 through PLAT-014 API scaling](2026-12-18-api-scaling.md) cover local scheduler locks,
  rollout and connection budgets, WebSocket design choices and deferred reconnect, partition
  and SockJS work.

- [PLAT-011 Preserve inbound SIP identities](2026-11-18-platform-and-delivery.md#plat-011-preserve-inbound-sip-identities) keeps the original production namespace across the Callvia move. Implemented locally, deployment pending. Update active callbacks at cutover and [review inbound agents before cleanup](../../apps/api/docs/superpowers/plans/2026-12-17-callvia-domain.md#before-the-full-cleanup).

- [PLAT-010 Move web and API to Callvia](2026-11-18-platform-and-delivery.md#plat-010-move-web-and-api-to-callvia) records the direct cutover without overlap or redirects. Web and API changes are implemented locally. The user handles external settings. Deployment is pending.

- [CALL-032 Campaign task import review](2026-11-18-campaigns-and-calling.md#call-032-campaign-task-import-review) records the API implementation of CSV and CRM review, preserved edits and selections, active campaign imports, duplicate checks and the provisional 500-row threshold. Deployment is pending.

- [CALL-031 Start fresh with universal scripts](2026-11-18-campaigns-and-calling.md#call-031-start-fresh-with-universal-scripts) records the API reset flag and recreation of all 16 protected presets. Deployment is pending.

- [AGENT-015 Inbound script defaults](2026-11-22-shared-agent-configuration.md#agent-015-inbound-script-defaults) allows incomplete paused drafts and requires campaign defaults for every used token before activation and provisioning in the API checkout.

- [CALL-030 One script per campaign](2026-11-18-campaigns-and-calling.md#call-030-one-script-per-campaign) replaces separate CALL, RPC and MESSAGE assignments in the API checkout.

- [CALL-029 Shared scripting across campaign types](2026-11-18-campaigns-and-calling.md#call-029-shared-scripting-across-campaign-types) limits automatic contact fallbacks to the seven in the handoff.

- [CALL-028 Dynamic fields API cutover](2026-11-18-campaigns-and-calling.md#call-028-dynamic-fields-api-cutover) replaces the old API request and response fields with string maps.

- [LEGAL-001 legal document publication and preview](2026-11-30-legal-documents.md) records the implemented API, case-sensitive paths and deferred acceptance decisions.

- [SUB-027 fixed allowances on package assignment](2026-11-18-subscriptions-and-call-limits.md#sub-027-fixed-allowances-on-package-assignment) replaces percentage allocation for new assignments.

- [SUB-026 tenant billing and minute mix](2026-11-18-subscriptions-and-call-limits.md#sub-026-tenant-billing-display-minute-mix-and-combined-top-ups) covers allocation, invoice display, combined top-ups and transfer overage.

- [SUB-025 forced unassignment and tenant history](2026-11-18-subscriptions-and-call-limits.md#sub-025-forced-unassignment-and-tenant-history) documents immediate access removal and administrator-visible assignment events.

- [SETTINGS-001 usage and Settings table contracts](2026-11-26-settings-usage.md) records signed usage balances, inventory and classifier paging, and preset ownership.

- [AGENT-014 creation-time CALL presets](2026-11-22-shared-agent-configuration.md#agent-014-creation-time-call-presets-and-campaign-authored-instructions) records the 16 industry-independent templates, removal of industry from campaigns and presets, and editable inbound routing examples.
- [AGENT-013 inbound routing pilot](2026-11-22-shared-agent-configuration.md#agent-013-scripted-destinations-for-inbound-routing) allows Vapi to select a scripted phone number for Twilio. Production rollout and smoke checks passed for API `67b94a8`. Campaign 77 reached payment screening and the transfer ended cancelled. A subsequent appointment transfer connected.

- [Shared agent configuration](2026-11-22-shared-agent-configuration.md): AGENT-001 records
  requested common fields and templated prompts; AGENT-002 records failed-transfer behavior and billing
  limits; AGENT-003 implements shared catalogues/configuration and the accepted Vapi warm transfer in
  the API checkout; AGENT-004 consolidates the catalogue HTTP handlers. The final check-in review
  passed the MySQL-enabled build with 927 tests passed and one opt-in live test skipped. Live transfer behavior,
  human-leg billing evidence, frontend and deployment remain separate.
  The 2026-11-23 integration with API `master` is recorded in the same document: 939 tests passed,
  one opt-in live test skipped, using a temporary 2 GB test heap after the default-heap run exhausted memory.
  AGENT-005 preserves NexCall's inbound SIP entry route while investigating failed human transfers;
  native Twilio inbound routing was not selected. Proposed corrections remain unverified.
  AGENT-006 records the user's server-controlled transfer proposal and webhook/conference design
  considerations; its operator-acceptance question is subsequently addressed by AGENT-007/008.
  AGENT-007 implements the user's explicitly approved press-1 prototype and records a successful
  live campaign-70 pilot with provider-confirmed bridging and user-confirmed two-way audio.
  AGENT-008 supersedes the pilot's allowlist, keypad acceptance and 60-second human cap in the
  checkout with all-agent inbound eligibility and shared RO/EN spoken handover messages/acceptance.
  Local MySQL-enabled build passed (1,247 passed, one optional live test skipped); final focused
  checks passed 155 tests and bootJar. API master `98730bc` is deployed with successful smoke checks;
  Live RO checks confirm inbound DA/audio, unanswered fallback and recognized NU refusal, plus
  outbound DA/messages/audio through normal campaign-71 dispatch. EN, outbound negative cases,
  >60-second human duration and other existing profile refreshes remain separate.
  AGENT-009's initial inbound-only draft is superseded by AGENT-010: both histories share five
  fields and normalized lowercase statuses, with retained inbound outcomes and persisted Vapi
  evidence. Full MySQL-enabled build passed (1,332 passed, one optional live test skipped); final
  checks after removing redundant inclusion annotations passed 236 tests (83 MySQL) and bootJar.
  API master `394cadd` and the web handoff are pushed; its production workflow is queued.
  Deployment verification and client integration remain separate.
  AGENT-011 implements inbound transferring → inProgress after acceptance → completed on original
  caller end, using the same interaction and existing after-commit socket hint. The MySQL-enabled
  build passed 1,351 tests with one optional live test skipped; final focused checks passed 158
  tests and bootJar. It is local only; rollout and client integration remain separate.
  AGENT-012 moves the inbound caller announcement to the campaign voice before Twilio dials the operator.
  SUB-023 charges full agent-started calls to AI minutes. Missing transfer-outcome callback reconciliation remains open. Inbound
  whole-call recording is published under CALL-019, with live continuity verified for interaction 28.

| Record | Scope |
|---|---|
| [CRM and campaign baseline](2026-11-05-crm-backend.md) | Original CRM-001 through CRM-024, with replacement links for changed behavior |
| [Platform and delivery](2026-11-18-platform-and-delivery.md) | Repository boundaries, monolith, deployment, storage, identity, dates and documentation. [PLAT-009](2026-11-18-platform-and-delivery.md#plat-009-correlate-api-request-and-workflow-logs) records the implemented correlation for API requests, external calls and background work. |
| [Campaigns and calling](2026-11-18-campaigns-and-calling.md) | Task selection, dispositions, hours, attempts, retries, recordings, scripts and duplication. DASH-001 counts Collections callbacks as inbound and NexCall dials as outbound. DASH-002 preserves deleted campaigns in historical dashboard reports. DASH-003 defines campaign counts and transfer duration. DASH-004 defines the denominator, start-day attribution and tenant scope. DASH-005 distinguishes wrong-party conversations from invalid numbers and specifies when deleted campaigns count. DASH-006 excludes missing durations from averages. DASH-007 records the overview and picker implementation. CALL-018 fixes local rejection of valid Vapi Cloudflare R2 recording links; CALL-019 implements opted-in whole-call inbound Twilio capture and disables inbound Vapi audio. CALL-020 uses the original caller duration for inbound interaction history. CALL-021 exposes outbound recording availability. CALL-022 selects Twilio original-leg capture for new outbound agent calls. CALL-023 ends historical Vapi playback. CALL-024 localizes outbound summaries to the campaign language. CALL-025 follows the original outbound caller through transfer and hang-up. CALL-026 protects active campaign settings and checks subscription eligibility at creation, activation and call admission. CALL-027 limits outbound task removal to untouched To Do tasks. |
| [Inbound routing and agents](2026-11-18-inbound-routing-and-agents.md) | IN-008/IN-009/IN-010 implemented; direct Twilio onboarding and API-wide preflight removal IN-011/IN-012 implemented and locally verified ([plan](../../apps/api/docs/superpowers/plans/2026-11-18-twilio-number-onboarding.md)); client integration and rollout remain separate |
| [Number associations and release](2026-11-19-number-associations-and-release.md) | NUM-001 through NUM-005 implemented in the API checkout; role-scoped associations/counts, database release to the pool, restart guards and zero-live local Vapi cleanup; frontend handoff delivered, production rollout separate |
| [Voice catalog, CRM export and campaign language](2026-11-19-voice-catalog-crm-and-language.md) | CRM-027 requires a separate save per inbound interaction; CRM-026 distinguishes contact links and timeline entries. CRM-025/CALL-013/NUM-006 implemented locally; CALL-015/016 defaults and language fallbacks verified with 767 tests and bootJar; CALL-017 [API implementation and handoff complete](../../apps/api/docs/api/campaign-voice-selection-web-handoff.md), verified with 826 tests and bootJar after one review/fix pass; VOICE-002 shares private/custom voices, VOICE-003 accepts available previews, VOICE-004 records exact identities and bounded live reads; VOICE-005 implements inbound shared voices (2026-11-22); localization, frontend and deployment remain separate |
| [Subscriptions and call limits](2026-11-18-subscriptions-and-call-limits.md) | Commercial terms, settlement, usage, rollout, overrun and duration controls. SUB-024 records the requested split between AI and operator usage after transfer. |

The 2026-11-18 records consolidate the dated plans, handoffs and current implementation available
in this checkout. Their filenames identify the consolidation date, not a new approval date.
Original dates and historical CRM IDs remain intact. An implementation choice is not attributed
to the user unless the source records that authorization.

## Status meanings

2026-11-24: [SUB-022](2026-11-18-subscriptions-and-call-limits.md#sub-022-unpublish-after-all-tenants-request-unassignment)
supersedes SUB-021: unpublish requires removal requested or completed for every assignment;
scheduled paid/trial access continues unchanged and does not block catalogue editing.

2026-11-24: [SUB-021](2026-11-18-subscriptions-and-call-limits.md#sub-021-edit-catalogue-packages-independently-of-assigned-subscriptions)
initially allowed unpublish/edit with any assignments; superseded by SUB-022's explicit unassignment prerequisite.

2026-11-24: [SUB-020](2026-11-18-subscriptions-and-call-limits.md#sub-020-unpublish-after-completed-unassignment)
initially allowed unpublish after completed unassignment; its remaining restriction is superseded by SUB-021.

2026-11-24: [SUB-019](2026-11-18-subscriptions-and-call-limits.md#sub-019-tenant-subscription-cancellation)
adds current-period cancellation, immediate unpaid removal, preserved trial/payment history and
fresh assignment after completion; scheduled trial cancellation blocks base payment.

2026-11-23: [SUB-018](2026-11-18-subscriptions-and-call-limits.md#sub-018-package-trials)
adds one trial per tenant, independent AI/operator trial pools, day expiry awaiting the original
invoice, immediate fresh paid access on settlement, and migration/rollout requirements.

2026-11-23: [SUB-017](2026-11-18-subscriptions-and-call-limits.md#sub-017-package-unpublish-and-retirement)
adds unused-package unpublish, draft-only editing and preserved archival billing, with one
[consolidated subscription API handoff](../../apps/api/docs/api/subscriptions-web-handoff.md).

2026-11-23: [SUB-016](2026-11-18-subscriptions-and-call-limits.md#sub-016-current-tenant-subscription-and-access)
adds a current-tenant subscription/access read after login, with identity-derived scope and separate
subscription gates. API verification, client wiring and deployment are tracked separately.

2026-11-23: [SUB-015](2026-11-18-subscriptions-and-call-limits.md#sub-015-positive-integer-package-price-duration)
replaces fixed 1/3/12-month price terms with any positive integer month duration, retaining one-month
packages. API implementation and verification are separate from client integration and deployment.

2026-11-22: [VOICE-005](2026-11-19-voice-catalog-crm-and-language.md#voice-005-inbound-uses-the-shared-voice-catalog)
implements inbound use of the shared voice catalog and removes `/api/inbound/voices`.
The subsequent [VOICE-006](2026-11-19-voice-catalog-crm-and-language.md#voice-006-remove-inbound-legacy-voice-compatibility)
removes legacy voice compatibility by explicit user instruction.
Client integration and deployment remain separate.

| Status | Meaning |
|---|---|
| Accepted | An explicit decision or agreed requirement; implementation status is stated separately where needed |
| Implemented | Present in the inspected checkout; this does not assert deployment or a fresh test run |
| Proposed | Described in a source plan, without implementation or acceptance established |
| Deferred | Explicitly outside the current delivery or awaiting a separate decision |
| Superseded | Historical decision retained with a link to its replacement |

Approval and delivery are separate facts. Where code resolves an old proposal but no user approval
is recorded, the entry says **Implemented · Technical choice**. Do not convert that into an
accepted product decision. Historical test reports retain their original dates and counts;
documentation consolidation does not rerun those tests.

## Maintaining the record

Follow the [root repository instruction](../../AGENTS.md#decision-log). Update the relevant topic
and index in the same task that changes a decision. Include its reason, scope, consequences and
evidence. Preserve replaced choices and link both directions. Keep genuinely unresolved work
visible, including the proposed [callback-time extension](2026-11-18-campaigns-and-calling.md#call-007-optional-callback-time)
and deferred subscription features.
