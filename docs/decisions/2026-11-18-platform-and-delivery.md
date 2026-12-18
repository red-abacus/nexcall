# Platform and delivery decisions

Consolidated on 2026-11-18 (Europe/Bucharest). Status meanings and provenance rules are in the
[decision index](README.md).

### PLAT-001 Preserve independent application repositories

**Status:** Accepted · Repository instruction; implemented structure.

The parent tracks Angular web, Spring API and Flutter mobile as independent Git submodules.
Keep each application's dependency manager, build tools, lockfiles and history. Do not introduce
cross-application source imports or incidental toolchain upgrades. Git actions and deployments
require the user's authorization. This preserves independent verification and delivery.

Sources: [root guidance](../../AGENTS.md), [repository ownership](../monorepo.md#repository-ownership).

### PLAT-002 Run one modular monolith with local module boundaries

**Source dates:** 2026-07-07 and 2026-07-23. **Status:** Implemented · Architecture choice.

Run the API as one root Gradle application with domain modules in packages and local
`*ModuleDependencies` facades. Preserve external endpoint paths and separate persistence units.
The original plan's Java 11, separate Gradle library modules, port/adapters and dual runtime
profiles are historical, superseded by the current root application and Java 25 baseline.
Framework versions remain owned by the actual build, not old plans.

Sources: [original migration](../../apps/api/docs/superpowers/plans/2026-07-07-modular-monolith-migration.md),
[API architecture](../../apps/api/README.md#module-boundaries), [build](../../apps/api/build.gradle),
[settings](../../apps/api/settings.gradle).

### PLAT-003 Deploy applications independently on GKE

**Source dates:** 2026-07-23 and 2026-07-26. **Status:** Implemented configuration · Technical choice.

Build the API as one JVM image and the web as static Angular assets served by Nginx with SPA
fallback. Use each application's Helm chart and the root deployment workflows where applicable.
Keep secrets server-side. The July deployment plan's temporary Hibernate `update` policy is
superseded for the customer/users schemas by Liquibase and validation. Do not treat old branch,
host or framework values in a plan as current configuration or proof of a live deployment.
See [PLAT-010](#plat-010-move-web-and-api-to-callvia) for the replacement public hostnames.
See [PLAT-012](2026-12-18-api-scaling.md#plat-012-coordinate-scheduled-work-and-budget-api-capacity)
for the API rollout policy and database capacity controls.

Sources: [API deployment plan](../../apps/api/docs/superpowers/plans/2026-07-23-github-actions-kubernetes-deployment.md),
[web deployment plan](../../apps/web/docs/plans/2026-07-26-nexcall-ui-gke-deployment.md),
[web monolith compatibility](../../apps/web/docs/plans/2026-07-26-nexcall-api-monolith-compatibility.md),
[API deployment guide](../../apps/api/docs/deployment-gke.md), [web deployment guide](../../apps/web/docs/deployment-gke.md).

### PLAT-004 Optional Firebase and browser-specific Twilio tokens

**Source date:** 2026-07-27. **Status:** Implemented · Technical choice.

Missing Firebase credentials disable push delivery while preserving startup and device record
operations. Browser Voice SDK clients request `WEB` Twilio tokens containing the TwiML App SID
without mobile push credentials. Keep Android/iOS token support separate and issue tokens only
on the server. This removes mobile-only credential requirements from browser calling.

Sources: [Firebase plan](../../apps/api/docs/superpowers/plans/2026-07-27-optional-firebase-credentials.md),
[browser token plan](../../apps/web/docs/plans/2026-07-27-web-twilio-access-token.md),
[Firebase configuration](../../apps/api/src/main/java/com/nexcall/monolith/modules/notifications/config/FirebaseDisabledConfiguration.java),
[Twilio service](../../apps/api/src/main/java/com/nexcall/monolith/modules/twilio/service/TwilioService.java).

### PLAT-005 Replace Azure storage with Google Cloud Storage

**Source date:** 2026-11-13. **Status:** Implemented · Migration choice.

Use private GCS buckets for profile photos and CRM attachments with workload identity and IAM
signing. Photos use 30-minute signed GET URLs. CRM writes are create-only, downloads stay behind
tenant authorization, and orphan cleanup remains durable. Preserve the client response fields.
This replaces the Azure storage retained in historical [CRM-022](2026-11-05-crm-backend.md#crm-022--api-simplification-backlog).
Production bucket/IAM setup and provider checks remain deployment work. Historical cleanup of
stale object references requires a separate decision.

Sources: [storage migration](../../apps/api/docs/superpowers/plans/2026-11-13-azure-to-google-cloud-storage.md),
[storage implementation](../../apps/api/src/main/java/com/nexcall/monolith/shared/dto/services/CloudStorageService.java),
[CRM storage](../../apps/api/src/main/java/com/nexcall/monolith/modules/customers/crm/CrmAttachmentStorage.java).

### PLAT-006 Archive orphaned tenant admins and preserve identity history

**Source date:** 2026-11-13. **Status:** Implemented · Lifecycle choice; rollout is gated.

Deleting a tenant revokes its admin memberships and queues user archival only when the admin has
no membership in another live tenant, including suspended memberships. Retain old IDs and
historical email snapshots; permit email reuse after archival commits. Authorize HTTP, refresh
and STOMP by signed user ID, not reusable email. Coordinate the two databases through durable
revocation work. Drain older replicas before enabling archival/email reuse and retain an
ID-aware rollback image. Cleanup of tenants deleted before rollout remains a separate decision.

Sources: [lifecycle plan](../../apps/api/docs/superpowers/plans/2026-11-13-tenant-admin-soft-delete.md),
[revocations](../../apps/api/src/main/java/com/nexcall/monolith/modules/customers/services/TenantAdminRevocations.java),
[lifecycle tests](../../apps/api/src/test/java/com/nexcall/monolith/api/TenantAdminLifecycleTest.java).

### PLAT-007 Preserve business date and diagnostic timestamp contracts

**Status:** Implemented · Existing API contract; original approval date not established here.

Use `dd/MM/yyyy` for business dates and `dd/MM/yyyy HH:mm` for business date-times. Technical
events and billing boundaries retain their ISO timestamp contracts. Provider-specific formats
remain provider-specific. Do not heuristically accept both month-first and day-first dates.

Sources: [API date contract](../../apps/api/README.md#api-date-contract),
[date constants](../../apps/api/src/main/java/com/nexcall/monolith/shared/utils/Constants.java).

### PLAT-008 Domain packages and shared web presentation

**Status:** Implemented · Existing web architecture; original approval date not established here.

Keep the Angular application as the host for routing, authentication and runtime configuration.
Domain packages own their presentation, NgRx state and data access through public package APIs;
reusable controls belong to UX, with shared calling contracts and workflow UI kept separate.
Libraries receive host configuration rather than importing application environments. Preserve
lazy loading, permissions and each package's independent build. Angular 15/TypeScript 4.9 and
the pinned Node/npm configuration remain the current toolchain; a feature extraction is not
permission to upgrade them or introduce unsupported standalone/Signals patterns.

Sources: [web architecture](../../apps/web/docs/architecture.md),
[package structure](../../apps/web/docs/structure.md), [build guide](../../apps/web/docs/build-and-run.md).

### PLAT-009 Correlate API request and workflow logs

**Source and approval date:** 2026-11-19. **Status:** Implemented and locally verified in the API checkout.
**Origin:** Explicit troubleshooting requirement and user-approved API implementation plan.
The full suite and bootJar passed locally, with 837 tests passing (140 on MySQL), one opt-in live
Vapi test skipped and zero failures. Deployment remains separate.

Keep the server-generated `X-Request-ID` and make it available to existing browser origins. Scope
it to the incoming API request and in-process continuations. Provider response IDs remain distinct.
Use an independent `runId` for scheduled work and link callbacks, retries and projections by
existing call attempt, operation, job or agent revision IDs.

Use the existing container logging pipeline. INFO covers significant changes, failures and slow
requests (one second by default). DEBUG adds routing, upstream exchange details and expected skip
reasons. Distinguish work prepared inside a transaction from a successful commit and distinguish
the HTTP status sent from the outcome of later streaming work.

The implementation removes password mismatch values and other identified contact data from log sites.
Legacy CSV intake parses sequentially so OpenCSV cannot print conversion input on a worker thread.
Provider logs keep recognized validation descriptions and safe correlation IDs, while withholding
free-form upstream diagnostics that may contain customer content. Number recovery uses the logged
operation ID and pod attribution instead of a published owner token. Already verified stateless
authentication is saved as a request attribute so Spring can authenticate the same async redispatch.

Production log volume and retrieval across pods remain rollout checks. The current rollout
instructions are in the API troubleshooting guide.

Sources: user approval in this chat, [API logging plan](../../apps/api/docs/superpowers/plans/2026-11-19-api-request-and-workflow-logging.md),
[troubleshooting guide](../../apps/api/docs/deployment-gke.md#find-failed-api-requests).

### PLAT-010 Move web and API to Callvia

**Decision date** 2026-12-17 · **Accepted** · Explicit user decision in the domain migration request.
**Delivery** Implemented in the web, API and parent checkouts on 2026-12-17. External
configuration, deployment and live verification remain pending.

| Service | Retire | New public origin |
|---|---|---|
| Angular web | `https://nexcall.abac.software` | `https://platform.callvia.app` |
| Spring API | `https://api.nexcall.abac.software` | `https://api.platform.callvia.app` |

This replaces the public host choices in the July web plans cited by [PLAT-003](#plat-003-deploy-applications-independently-on-gke).
Retain independent GKE releases, existing paths, authentication and calling contracts.
Retirement covers both former service hosts, with no permanent redirect. The shared
`abac.software` zone, mail identity, mobile deep links, branding and Callvia apex are outside scope.
Users should expect a fresh sign-in and may need to grant browser microphone access again.

**Cutover decision, 2026-12-17** · Explicit user clarification in this chat.
Switch directly with no overlap. This replaces the initial proposal to serve both sets of
hosts and validate both signing origins. Keep one public hostname per application and remove
old routes, DNS records and trust at cutover. Old tabs and emailed links will stop working.
The user explicitly owns external configuration changes, including DNS, Twilio, Vapi and
GitHub Actions variables. Repository work includes application configuration, Helm values,
checked-in workflow files, tests and documentation. Deployment remains separate.

**Implementation** The Angular builds use the Callvia API for live services. The mocked
variant retains its local authentication and socket placeholders and uses Callvia for its
users API. Both web workflows default to the new host. The API chart supplies the public
host, UI links and allowed origins for REST and SockJS. Localhost access remains available.
The existing API workflows still require the [GitHub variables](../monorepo.md#optional-parent-deployment-workflows).
The parent workflow uses its pinned submodule versions until those pins are updated.

**Local verification** Both production charts passed lint and rendering, including the API
with inbound and Vapi enabled. The API MySQL 8.0 test and bootJar run passed 1,418 tests
with one opt-in live Vapi test skipped. The web production build, lint and 20 focused tests passed.
The full Angular host suite had 13 failures, all reproduced on unmodified web revision
`f5746f4`. No retired host remained in the production bundle or rendered manifests.

**Proposed execution** Use a maintenance window to drain calls and replace the endpoints.
[PLAT-011](#plat-011-preserve-inbound-sip-identities) supersedes the initial plan to regenerate
SIP identities when updating the public origin. Update stored HTTP callbacks separately.
Check provisioned routes before resuming calls. Preserve localhost development access.
Use a 300-second DNS TTL during the change and consider 3600 seconds once verified.
Live overrides, provider inventory, DNS targets and timing remain unverified.

Sources and execution order are in the [API and cutover plan](../../apps/api/docs/superpowers/plans/2026-12-17-callvia-domain.md)
and [web plan](../../apps/web/docs/plans/2026-12-17-callvia-domain.md).
See [inbound identity generation](../../apps/api/src/main/java/com/nexcall/monolith/modules/customers/inbound/InboundAgentProperties.java)
and [shared signed Voice webhook](2026-11-18-inbound-routing-and-agents.md#in-006-one-shared-signed-voice-webhook).

### PLAT-011 Preserve inbound SIP identities

**Decision date** 2026-12-17 · **Origin** Explicit user request to preserve existing SIP behavior
when changing domains. Pinning the provider namespace is a technical choice.
**Status** Implemented in the API checkout. Deployment and live provider verification pending.

The original [PLAT-010](#plat-010-move-web-and-api-to-callvia) rollout assumed SIP identities
would change with the API origin. Both incoming call routing and Vapi provisioning use the
same namespace for each campaign. Deriving it again from the Callvia origin would change the
namespace from `92be57` to `811323` and disconnect existing routes.

Production now supplies `inbound.providerNamespace: "92be57"` independently of DNS. With the
same campaign ID, SIP secret and region, the username, password, URI and Vapi resource naming
remain compatible. Unconfigured deployments retain origin-based derivation. Only the new
origin is used for generated webhooks and signature verification. No old hostname is required.

Confirm existing Vapi names use the expected prefix before release. An actual prior origin
override or routes already created with a different namespace require reconciliation.
Existing assistant and transfer tool endpoints still need an update. Resaving agents is
optional if the stored URLs are updated directly. No external changes were made.

**Open follow-up requested by the user on 2026-12-17** Review existing inbound agents and
SIP routes [before the full cleanup](../../apps/api/docs/superpowers/plans/2026-12-17-callvia-domain.md#before-the-full-cleanup)
in the next few days. The cleanup date is open. Active callback updates and the pilot call
remain part of cutover. Changing the namespace is a separate migration decision.

**Verification, 2026-12-17** The follow-up API build with MySQL 8.0 passed 1,425 tests.
The opt-in live Vapi test was skipped. Tests compared both SIP regions and checked the
new callback URLs against a local provider stub. Helm lint and renders confirmed the
production namespace with inbound calling enabled and origin derivation in the base chart.

Sources include the user's clarification in this chat, the [configuration](../../apps/api/src/main/java/com/nexcall/monolith/modules/customers/inbound/InboundAgentProperties.java),
[production chart](../../apps/api/deploy/helm/nexcall-api/values.prod.yaml) and
[cutover instructions](../../apps/api/docs/superpowers/plans/2026-12-17-callvia-domain.md#3-update-provider-settings-while-calls-are-paused).

### DOC-001 Maintain decisions centrally and send only contract differences to web

**Decision date:** 2026-11-18. **Status:** Accepted · Explicit user instruction; documented here.

Keep current decisions under the parent's `docs/decisions`, reconcile outdated statuses and
maintain the log during future tasks. Preserve origin and historical replacements. Create a
web handoff only when the backend differs from the web proposal; document those differences
instead of repeating unchanged contracts. Plans and handoffs support the decision log rather
than replacing it.

Sources: the user's instructions in this chat, [root guidance](../../AGENTS.md#decision-log),
[subscription contract differences](../../apps/api/docs/api/subscriptions-web-handoff.md).
