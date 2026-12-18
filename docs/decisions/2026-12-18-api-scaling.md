# API scaling decisions

**Source date** 2026-12-18. The user reviewed the two-pod assessment, annotated the
WebSocket proposal and separately requested local implementation of scheduling and
Kubernetes/MySQL controls. The [API plan](../../apps/api/docs/superpowers/plans/2026-12-18-api-scaling.md)
tracks scope and follow-ups. The subsequent [two-pod request](#plat-015-two-production-api-pods-with-hazelcast)
sets the replica target. [PLAT-016](#plat-016-release-without-live-listening) defines the feature scope.
[PLAT-017](#plat-017-two-pod-trial-in-unused-production) sets the infrastructure
constraints and moves operational checks to after deployment.
[PLAT-018](#plat-018-local-api-implementation) records the subsequent API work.
[PLAT-021](#plat-021-direct-two-pod-upgrade) sets the current release procedure.

### PLAT-012 Coordinate scheduled work and budget API capacity

**Implemented locally** · Explicit user request and rollout choice. The user selected
one surge pod, zero planned unavailability and preferred placement on separate nodes.
The one-replica setting applies to this preparatory stage. PLAT-015 replaces it as
the release target. [PLAT-018](#plat-018-local-api-implementation) covers cross-pod delivery.

The API starts schedulers and four database pools in each replica. Concurrent nightly
snapshots can inflate historical operator totals. Each replica also competes for
connections to the same MySQL server, including during updates.

**Technical choices** Use separate MySQL-backed ShedLock leases for campaign maintenance,
review and preview expiry, subscription period refresh and historical recording scans.
Retain independent claim-based workers and local session checks. Skip existing daily
snapshots on retry and enforce campaign/date uniqueness in migration 055. Existing duplicates
require review before migration. Leases do not guarantee automatic catch-up after failure.

The chart caps each API JVM at 20 pooled connections and budgets up to 120 for two
generations together. These are starting allocations pending live measurements. The
preparatory one-pod value was replaced by two in PLAT-018. Availability during node loss, placement
capacity, database headroom and shutdown with live calls remain unverified.

**Local checks** The MySQL-enabled Gradle test and bootJar build passed with 1,427 tests
passing and one optional live Vapi test skipped. Concurrent Spring schedulers against MySQL 8.0, repeat snapshots,
independent pool binding and chart checks passed. Two local packaged JVMs shared a
temporary MySQL server, reached readiness, logged one daily execution within the lock
window and completed graceful HTTP shutdown. This did not exercise GKE or live providers.

Sources include the user's scope and rollout replies, [campaign scheduler](../../apps/api/src/main/java/com/nexcall/monolith/modules/customers/schedulers/CampaignScheduler.java),
[migration](../../apps/api/src/main/resources/db/changelog/055-scheduled-jobs.xml),
[Helm deployment](../../apps/api/deploy/helm/nexcall-api/templates/deployment.yaml) and
[capacity and migration guide](../../apps/api/docs/deployment-gke.md#api-replicas-and-migration-055).

### PLAT-013 WebSocket routing and live listening

**Partly superseded by [PLAT-016](#plat-016-release-without-live-listening)** ·
Renewable presence remains in scope. The audio route below is historical research.

**Original design direction** · User feedback on the 2026-12-18 WebSocket review.
Renew expiring session registrations and cache authorized listener routes locally
where Twilio frames arrive. Invalidate them when listening or ownership changes.
This limits stale presence after a crash and avoids a remote lookup per audio frame.
PLAT-018 initially used a 15-second lease. [PLAT-019](#plat-019-api-release-review) replaces it with a
30-second lease. Production performance remains open.

**Proposed technical choices** Use Hazelcast for transient routing and targeted delivery
to operator sessions. Publish committed task and provisioning updates across pods before
applying local subscriber and tenant checks. Preserve [IN-007](2026-11-18-inbound-routing-and-agents.md#in-007-provisioning-updates-after-commit).
The user asked whether Twilio could deliver live audio directly. A muted browser participant
could bypass API audio forwarding on conference calls. This is a research option only.
The subsequent [PLAT-015](#plat-015-two-production-api-pods-with-hazelcast) selects Hazelcast
and defers the muted participant option.

Sources include the user's audio and session annotations, [former stream handler research](../../apps/api/docs/superpowers/reports/2026-12-18-live-listening.md),
[Twilio Media Streams](https://www.twilio.com/docs/voice/media-streams) and
[Twilio supervisor monitoring](https://www.twilio.com/docs/taskrouter/contact-center-blueprint/call-control-concepts#supervisor-monitor-mid-call).

### PLAT-014 Future replica reliability improvements

**Deferred** · Explicit user instructions in the reconnect, partition and SockJS
annotations on 2026-12-18. No target release has been set.

- Recover still-live inbound call details on reconnect. A missed transient notification
  may otherwise leave an operator without context. Do not re-ring a completed call.
- Define behavior during a network partition and monitor membership. Evaluate three
  Hazelcast members with a minimum of two for protected maps. This can keep the larger
  partition operating after detection. The user asked about a third pod and did not
  select a new replica count or protection policy.
- Add session affinity for SockJS fallback HTTP requests. The browser and Twilio
  establish independent connections, so browser affinity cannot co-locate both.

Sources include [the API follow-ups](../../apps/api/docs/superpowers/plans/2026-12-18-api-scaling.md#future-versions-requested-by-the-user),
[Hazelcast split-brain protection](https://docs.hazelcast.com/hazelcast/5.7/network-partitioning/split-brain-protection)
and [Spring SockJS fallback](https://docs.spring.io/spring-framework/reference/web/websocket/fallback.html).

### PLAT-015 Two production API pods with Hazelcast

**Source date** 2026-12-18 · **Partly superseded by [PLAT-016](#plat-016-release-without-live-listening)**.
The two-pod target, direct calling, recording and Hazelcast remain. The original scope follows.

**Original target** · Explicit user request after reviewing
the live outgoing route. Plan the entire release before further implementation.
The initial target included two API replicas with Hazelcast, recording and live listening.
Keep direct operator calls. Defer the conference monitoring pilot from PLAT-013.
Existing conference routes remain in place. PLAT-014 follow-ups remain deferred.

**Context and consequences** The active TwiML application uses POST
`/api/twilio/outgoingCall`. A browser and Twilio can connect to different API processes.
The original plan retained the Twilio Media Stream relay alongside the existing
[Twilio recording policy](2026-11-18-campaigns-and-calling.md#call-023-serve-only-twilio-call-recordings).
Routing state must expire safely and listener access must be checked against the active
tenant and call. Adding pods alone cannot move established connections.

**Delivery** Planning only for this decision. At the read-only GKE check, one API
replica served revision `97809fe`, with one prior out-of-memory termination. PLAT-012
was local. [PLAT-018](#plat-018-local-api-implementation) subsequently implemented
cross-pod delivery in the API checkout. No production release has been made. Memory headroom remains open. Listener concurrency and media recovery
moved to deferred research. The staged rollout and test criteria are technical
proposals.

Sources include the user's request for planning, Hazelcast and two pods without a
conference migration, the [outbound TwiML](../../apps/api/src/main/java/com/nexcall/monolith/modules/twilio/service/TwilioService.java#L682),
[recording playback](../../apps/api/src/main/java/com/nexcall/monolith/modules/twilio/service/TwilioRecordingPlayback.java)
and [release plan and production observations](../../apps/api/docs/superpowers/plans/2026-12-18-api-scaling.md).

### PLAT-016 Release without live listening

**2026-12-18 · API implemented locally, client and deployment pending** · Explicit user decision in
the follow-up to the two-pod release checklist. This replaces the live monitoring
parts of [PLAT-013](#plat-013-websocket-routing-and-live-listening),
[PLAT-015](#plat-015-two-production-api-pods-with-hazelcast) and
[CALL-021](2026-11-18-campaigns-and-calling.md#call-021-expose-recording-availability-on-outbound-campaign-task-rows)
for this release. Keep two API replicas as the production target, current dialing
and [recorded playback](2026-11-18-campaigns-and-calling.md#call-023-serve-only-twilio-call-recordings).
The user intends to move to managed MySQL later.
[PLAT-017](#plat-017-two-pod-trial-in-unused-production) defers that migration and
supersedes the earlier staging and network enforcement prerequisites for this trial.

**Consequence** Live listening must be unavailable even to older clients. The original TwiML at `97809fe`
started monitoring before anyone requested it. Suppress that stream independently
of recording. There is no audio forwarding, listener ownership map, media capacity
target or conference migration in the scaling work. Manual listener access validation,
Twilio stream signature verification and stream-owner failure handling are recorded in
[deferred research](../../apps/api/docs/superpowers/reports/2026-12-18-live-listening.md).
PLAT-014 remains deferred.

**Technical choice implemented in [PLAT-018](#plat-018-local-api-implementation)** Use renewable presence and a shared Hazelcast
topic for small notification events. Each member checks local authorized sessions.
Keep HTTP requests on the receiving pod. No recipient-to-pod redirects or per-pod
topics are needed. The [release plan](../../apps/api/docs/superpowers/plans/2026-12-18-api-scaling.md)
records the node measurements, proposed memory test, isolation options, database
transition and rollback. Production was observed at one replica. Network changes
and the managed database move are deferred by PLAT-017.

### PLAT-017 Two-pod trial in unused production

**2026-12-18 · Accepted constraints, deployment pending.** The owner reports
production is unused. In annotations on the release review, the owner asked to
stay on free Hazelcast, avoid the GKE network change, retain the current MySQL
instance and validate the main operational concerns after deployment. This
updates [PLAT-016](#plat-016-release-without-live-listening). The two-replica
target, [PLAT-012 rollout settings](#plat-012-coordinate-scheduled-work-and-budget-api-capacity)
and exclusion of live listening remain in effect.

**Technical proposal** Use the existing Community Edition with private discovery,
one shared topic and renewable presence. Defer mutual TLS for this trial. No
paid security features, service mesh, policy enablement, node recreation or managed
database cutover are included. The original proposal staged standalone, discovery
and scale-out separately. [PLAT-021](#plat-021-direct-two-pod-upgrade) replaces
that sequence. Validate memory, surge placement, peer reachability,
delivery, jobs and recordings in the unused deployment with controlled traffic.

**Consequences** Other workloads may reach the member port. Discovery does not
authenticate members or encrypt traffic. The current MySQL pod remains a single
point of failure. Actual memory headroom, placement for a third pod, trust in other
workloads and readiness for real users remain unresolved. Deferring the controls
does not establish acceptance of these risks for customer traffic. No deployment,
network changes or post-deployment tests were performed in this planning update.

Sources include the user's 2026-12-18 release annotations, the
[execution plan and rollback](../../apps/api/docs/superpowers/plans/2026-12-18-api-scaling.md),
[deployment guide](../../apps/api/docs/deployment-gke.md#api-replicas-and-migration-055),
[Hazelcast editions](https://docs.hazelcast.com/hazelcast/5.7/getting-started/editions)
and [Kubernetes network policy defaults](https://kubernetes.io/docs/concepts/services-networking/network-policies/).

### PLAT-018 Local API implementation

**2026-12-18 · Implemented in the checkout, no deployment.** Explicit user request
to implement the [consolidated plan](../../apps/api/docs/superpowers/plans/2026-12-18-api-scaling.md)
for the API only. This implements the API scope of PLAT-013 and PLAT-015 as amended
by PLAT-016 and PLAT-017. The client may still offer its old listening controls.
The API denies those endpoints, no longer requests monitoring streams, and retains
existing dialing, recording and playback.

**Technical choices** Embedded Hazelcast Community uses DNS discovery and a
[versioned notification topic](../../apps/api/src/main/java/com/nexcall/monolith/shared/notification/NotificationBus.java).
Members process events locally, including the publisher. Operator registrations
use separate expiring IDs per connection. Directed messages are reconstructed
from current data after local subscriber checks. Delivery remains best effort.
Firebase map values are encrypted with a key derived from the mounted Firebase
credentials. Device re-registration is needed after key rotation or total cluster
loss. This is separate from the deferred member transport protections.

**Operational consequence** [Production values](../../apps/api/deploy/helm/nexcall-api/values.prod.yaml)
now request two pods with 2048 MiB each, a 2560 MiB memory limit and 1152 MiB heap cap.
The [API-local workflow](../../apps/api/.github/workflows/deploy-gke-prod.yml)
allows manual standalone recovery. [PLAT-019](#plat-019-api-release-review) introduced
a staged rollout requirement, superseded by [PLAT-021](#plat-021-direct-two-pod-upgrade). The parent
workflow and pinned gitlink are unchanged. The existing MySQL instance and
PLAT-017 constraints remain.

**Evidence** Two local packaged API containers discovered each other using DNS.
An authenticated test operator received one incoming call and one current task
per exercise, in both directions and locally. A suspended membership received
neither. Retired listening endpoints returned 403. The surviving member stayed
ready after peer shutdown. GKE placement, peak load, real provider behavior and
the separate web change remain unverified.

**2026-12-18 capacity clarification.** After the owner flagged autoscaling,
read-only GKE cluster and node pool queries confirmed three nodes and an
autoscaling maximum of six in `abac-infrastructure-nodes`. The 12m CPU gap
applied to the existing nodes. The rollout plan retains the 250m CPU request
and allows [GKE autoscaling](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/cluster-autoscaler)
to supply surge capacity. [Provisioning time and successful placement](../../apps/api/docs/superpowers/plans/2026-12-18-api-scaling.md#node-capacity)
remain untested. No cluster settings changed.

### PLAT-019 API release review

**2026-12-18 · Implemented and tested locally, deployment pending.** The owner
requested the four review fixes and confirmed that the notification POSTs
were obsolete microservice entry points. This amends [PLAT-018](#plat-018-local-api-implementation).
Remove `/api/notification/incomingCall` and `/api/notification/currentCallTask`.
[In-process notification calls](../../apps/api/src/main/java/com/nexcall/monolith/modules/customers/services/CustomerModuleDependencies.java)
and STOMP subscriptions remain supported. No external consumer migration is planned.

**Technical choices.** Slow provider work could delay session renewal and a
map scan per candidate could stall inbound calls. Use a dedicated per-pod
[session scheduler](../../apps/api/src/main/java/com/nexcall/monolith/modules/notifications/security/websocket/StompSessions.java)
and [operator-keyed leases](../../apps/api/src/main/java/com/nexcall/monolith/shared/notification/OperatorPresence.java).
Renew every five seconds with independent 30-second expirations. Read candidates
in one batch before taking operator locks. A 500 ms presence timeout or failure
makes socket availability unknown. Skip those candidates, retain eligible phone
forwarding and use the existing missed-call or offline handling. A disconnected
pod may leave stale presence for up to one lease. Monitor timeouts and renewal
duration under load. [PLAT-020](#plat-020-incoming-call-eligibility) narrows which sessions count as available.

**Release control.** The [API workflow](../../apps/api/.github/workflows/deploy-gke-prod.yml)
serializes its runs. Originally, routine runs required an installed Helm release
with deployed status, two replicas and discovery enabled. Only manual standalone
runs bypassed the check in this workflow. [PLAT-021](#plat-021-direct-two-pod-upgrade)
supersedes that prerequisite and keeps serialization.

Source and evidence include the owner's release-review annotations and subsequent
instruction to implement the fixes, the [local checks](../../apps/api/docs/superpowers/plans/2026-12-18-api-scaling.md#local-evidence-on-2026-12-18)
and [rollout tests](../../apps/api/tools/check-scaling.sh). Real GKE behavior,
provider traffic and peak concurrency still require validation.

### PLAT-020 Incoming call eligibility

**2026-12-18 · Explicit owner request, implemented and tested locally, deployment pending.**
The owner requested items 1 and 2 from the final API review. A campaign assignment
can survive suspension of tenant membership. A connected operator can also be
using only the task feed. Either case could cause Twilio to ring an operator
who would receive no incoming call context.

**Routing.** Require active OPERATOR membership in both the tenant and campaign
before selecting an operator, including telephone forwarding. Skip an ineligible
candidate and continue selection. If none qualify, use the existing missed-call
and callback handling. Keep the independent delivery-time check. On a repeated
provider request, suppress dialing a revoked operator without creating a second
attempt or rewriting the first attempt's history.

**Presence.** Only an authenticated operator subscribed to
`/user/client/incomingCall` counts as available for a browser call. The first
subscription on a connection starts a lease. Removing the last, disconnecting or
revoking the session withdraws it. Other tabs remain independent. Eligible phone
forwarding still works without a socket. A subscription does not prove that the
Twilio device can answer.

**Technical choices and sources.** [CallRecipients](../../apps/api/src/main/java/com/nexcall/monolith/modules/customers/services/CallRecipients.java)
shares the membership check across routing and delivery.
[StompSessions](../../apps/api/src/main/java/com/nexcall/monolith/modules/notifications/security/websocket/StompSessions.java)
tracks accepted subscription IDs locally and uses a fresh lease on resubscription.
The [API plan](../../apps/api/docs/superpowers/plans/2026-12-18-api-scaling.md#local-evidence-on-2026-12-18)
records local verification. GKE and live provider verification remain pending.

### PLAT-021 Direct two-pod upgrade

**2026-12-18 · Explicit owner decision · Implemented and verified locally, deployment pending.**
The owner requested removal of the [PLAT-019](#plat-019-api-release-review)
prerequisite after it blocked the first automatic upgrade. The read-only Helm
check showed revision 82 deployed with one replica and no discovery setting.

The [API workflow](../../apps/api/.github/workflows/deploy-gke-prod.yml) now applies
two replicas with discovery in one normal upgrade, including after a rollback
to one replica. This replaces the staged rollout proposed in PLAT-017. Manual
standalone recovery remains available. The next normal deployment restores the
two-pod target. Workflow serialization, Helm waiting and automatic rollback,
rollout verification and Helm tests remain in place.

Local checks rendered both workflow modes and passed the [scaling checks](../../apps/api/tools/check-scaling.sh).
The [release guide](../../apps/api/docs/deployment-gke.md#first-two-pod-release)
and [execution plan](../../apps/api/docs/superpowers/plans/2026-12-18-api-scaling.md#4-deploy-two-replicas)
cover recovery and post-deployment validation. Actual placement, discovery and
cross-pod delivery in GKE remain unverified.
