# Parent Incident: CAP-INC-001

- **Short description:** Customer Portal unavailable or degraded after the 2026.11.12 release
- **Business service:** Customer Portal
- **Status:** ACTIVE
- **Started:** 2026-11-12 14:03 IST
- **Impact:** Customers cannot reliably log in; reports and other portal pages are slow or unavailable. HTTP 503 errors and a reduced login success rate are reported.
- **Affected CIs:** `nginx-edge-01`, `portal-web`, `portal-api`
- **Probable cause (hypothesis):** The sequence of `portal-api` image pull failures, `portal-web` pods becoming unready, and edge-layer HTTP 5xx errors suggests that unhealthy application workloads are causing the portal outage. This is a correlation hypothesis, not a confirmed root cause.
- **Root alert:** CAPALR-000
- **Correlation basis:** All 18 child/root alerts occur within six minutes, target the Customer Portal service, and follow a coherent edge-to-workload symptom sequence. The first group ends with image-pull symptoms at 14:07:02; the login success alerts begin at 14:08:15, so the closely related second group is merged with the first for incident handling.
- **Owner group:** APP-PORTAL-L2
- **Supporting group:** K8S-PLATFORM-L3
- **Runbook:** `runbooks/portal_unreachable.md`
- **Suggested priority:** P1
- **Priority reasoning:** Impact 1 because the customer-facing business service is unavailable for multiple users; urgency 1 because work is actively blocked by HTTP 503 and login failures. Impact 1 + urgency 1 maps to P1.
- **First 3 read-only checks:**
  1. Review `portal-web` and `portal-api` pod status, readiness, events, and recent restarts in the `portal` namespace without modifying workloads.
  2. Inspect container image references and image-pull events for `portal-api`; compare the values with the 14:00 release inputs.
  3. Correlate nginx HTTP 5xx, login success rate, pod readiness, and deployment events on the same 14:03-14:09 timeline.
- **Linked capstone tickets:** CAP001, CAP002, CAP003, CAP004, CAP005, CAP008, CAP009
- **Duplicate ticket:** CAP008 is a follow-up to CAP001.
- **Child alerts:** CAPALR-000, CAPALR-001, CAPALR-002, CAPALR-003, CAPALR-004, CAPALR-005, CAPALR-006, CAPALR-007, CAPALR-008, CAPALR-009, CAPALR-010, CAPALR-011, CAPALR-012, CAPALR-013, CAPALR-014, CAPALR-015, CAPALR-016, CAPALR-017
- **Excluded unrelated alerts:** CAPALR-018 and CAPALR-019 (`HighCPU` on `srv-fin-app-02`) target the Finance Reporting service and are not linked to the portal symptom chain. Open or retain a separate service-specific investigation.
- **Human review:** The NOC/incident lead must approve the correlation, confirm scope, and verify that the priority and probable-cause hypothesis do not replace evidence-based RCA.
