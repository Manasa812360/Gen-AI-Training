# CAP-CHG-0001 - Permanent Customer Portal configuration hardening

**Status:** Draft for technical owner, Change Manager, peer review, and CAB. Not
approved or executed.
**Type:** Normal
**Requested by:** APP-PORTAL-L2
**Related incident:** CAP-INC-001
**Short description:** Correct all portal manifest defects and add release
validation that prevents broken images, selectors, and ingress hosts.

## Description

Emergency remediation REM-0003 corrected the live `portal-api` image from
`nginx:1.27-alpine-hotfx` to `nginx:1.27-alpine`. The source manifest still
contains the invalid image, a `portal-web-v2` Service selector that does not
match pod label `portal-web`, and the ingress typo
`portal.exmaple-corp.local`. This change brings source control into agreement
with the intended live state and adds gates that detect these defects before
activation.

## Configuration items

- `portal-web`
- `portal-api`
- `portal` ingress
- `k8s-prod-cluster-01`

## Planned window

Agreed low-traffic maintenance window: **TBD date, 23:00-01:00 IST**. CAB or the
Change Manager must record the actual date before approval.

## Implementation plan

1. Record the current approved `portal-web`, `portal-api`, Service, and ingress
   configuration and preserve a rollback manifest.
2. Update `portal-api` to the approved, pullable image reference.
3. Set the `portal-web` Service selector to `app=portal-web`, matching the
   Deployment labels.
4. After confirming the authoritative DNS/hostname, correct
   `portal.exmaple-corp.local` in the manifest and documentation.
5. Add CI validation for image availability, selector-to-label matching, and
   exact expected ingress host.
6. Validate the corrected manifest in non-production.
7. Apply the approved version-controlled manifest to production through the
   normal pipeline.
8. Record pipeline logs, rollout evidence, endpoint checks, ingress host,
   end-to-end login result, and approval references in the change record.

## Test plan

### Before implementation

1. Confirm the intended image digest/tag is available from the production
   registry.
2. Confirm the authoritative portal hostname with Application and DNS owners.
3. Validate the manifest against schema and run selector/host checks.
4. Prove in non-production that an unavailable image, unmatched selector, and
   incorrect host each fail the pipeline.
5. Confirm the current production Service has endpoints and that a rollback
   manifest is recoverable.

### After implementation

1. Confirm `portal-api` and `portal-web` rollouts succeed and all replicas are
   Ready.
2. Confirm the `portal-web` Service has at least one endpoint.
3. Confirm the ingress host exactly matches the approved DNS name.
4. Run the portal home and login smoke test.
5. Observe HTTP 5xx and login-success metrics for at least 15 minutes.
6. Confirm no unauthorised configuration or additional workload changed.

## Backout plan

**Documented and not yet tested.**

1. Stop the pipeline if any test fails or portal health degrades.
2. Restore the immediately previous approved manifest revision.
3. Use the approved, allow-listed rollback method for `portal-api` if required;
   retain human approval and an explicit namespace.
4. Re-run rollout, endpoint, ingress, and login verification.
5. Escalate to the Major Incident process if customer impact continues.

**Go/no-go stop conditions:** unconfirmed image or hostname, missing rollback
manifest, unavailable approval, failed non-production checks, missing endpoints,
failed login smoke test, or rising HTTP 5xx rate.

## Risk assessment

| Factor | Score | Reason |
|---|---:|---|
| Impact if it fails | 3 | Customer-facing portal could become unavailable. |
| Complexity | 2 | Three related manifest corrections plus automated validation. |
| Change history | 3 | This combined permanent change is first-time work in this lab. |
| Backout | 2 | Rollback is documented and executable but not yet rehearsed. |
| Timing | 1 | Planned for an agreed low-traffic maintenance window. |
| **Total** | **11/15** | **Medium** |

Required approvals: Change Manager and independent technical peer review.
**CAB:** Required if the final scope changes, if production validation indicates
broader impact, or under local policy for P1 corrective changes. Verify this
with the Change Manager before scheduling. No internet-exposed rule change is
requested; InfraSec sign-off is not currently required, but it becomes
mandatory if the final design changes ingress exposure.

## Communication

- Notify APP-PORTAL-L2, K8S-PLATFORM-L3, Service Desk, Incident Management, and
  the Change Manager before the window.
- Send start, validation, and closure updates.
- If a gate fails or customer impact appears, stop, begin rollback, and
  escalate to the Major Incident process.

## Approval status

- Technical owner: Pending
- Change Manager: Pending
- Peer reviewer: Pending
- CAB/local-policy determination: Pending
