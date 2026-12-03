# LEGAL-001 Legal document publication and preview

**30 November 2026 · Agreed requirement and explicit user decision · Implemented in the API checkout.** Source: the legal-documents backend handoff supplied for review and the corresponding Angular contract on web master. Following review, the user confirmed case-sensitive paths and requested API implementation. MySQL enforces uniqueness and lookups using an explicit ASCII binary collation. The web team owns the client rollout.

The API provides a platform-wide, administrator-managed plain-text catalogue with one editable draft per document, immutable numbered snapshots, a current-version pointer and independently withdrawable published URLs. This allows withdrawing the default URL while an older version remains public. Archive eligibility must inspect every version. Publication transitions require durable audit evidence.

Version-specific user acceptance, revocation and operation gates remain open for separate product decisions. Existing registration flags do not establish which version a user accepted. See the [API implementation plan](../../apps/api/docs/superpowers/plans/2026-11-30-legal-documents.md) for the contract, verification, case-sensitive path contract and later decisions.

Migration 052 adds the catalogue, version history, publication audit and create/publish replay receipts in the customer database. The [client handoff](../../apps/api/docs/api/legal-documents-web-handoff.md) describes the routes and rollout checks.

On 3 December 2026 the API was pushed to master at `5578659`. Deleting a restored, never-published draft releases its path and retains its archive and restore audit events. The MySQL-enabled build passed all five legal-document tests and 1,372 tests overall. One optional live Vapi test was skipped. Deployment and web integration verification are pending.
