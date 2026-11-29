# Post-Incident Review - CAP-INC-001

**Status:** Draft - requires Incident Manager and technical-owner review.

## 1. Summary

The 2026.11.12 Customer Portal release produced HTTP 5xx errors, unavailable
login, and degraded report access. Eighteen related alerts were correlated into
one P1 incident, with unhealthy portal workloads and an invalid `portal-api`
image reference as the primary technical evidence. An approval-gated image
correction restored `portal-api` availability; the permanent source-level
configuration and validation controls remain to be changed.

## 2. Impact and SLA

- **Business service:** Customer Portal
- **Priority:** P1
- **Customer impact:** Customers could not reliably log in; portal pages and
  reports were unavailable or slow.
- **Detected:** 14:03 IST, when critical HTTP 5xx alerts began.
- **Confirmed user impact:** CAP001 through CAP005 and CAP008.
- **Restoration evidence:** The approved image correction completed at
  2026-11-29 21:35 in the lab execution record, with `portal-api` 1/1 Ready and
  two `portal-web` endpoints.
- **SLA status:** **NOT DETERMINED** from available data. P1 response and
  resolution targets are 15 and 240 minutes respectively, but the incident's
  formal acknowledgement, restoration, and customer verification times are not
  all recorded in a single consistent timeline.

The gap between the scenario date and the lab execution date must be resolved
before this draft is used as the authoritative PIR.

## 3. Timeline (IST)

| Time | Event |
|---|---|
| 2026-11-12 14:00 | Release scenario begins. |
| 2026-11-12 14:03 | HTTP 5xx alerts begin on `nginx-edge-01`. |
| 2026-11-12 14:05 | `portal-web` PodNotReady alerts begin. |
| 2026-11-12 14:06 | `portal-api` image-pull alerts begin. |
| 2026-11-12 14:08 | Login-success-rate alerts begin. |
| 2026-11-29 21:33:59 | Unsafe namespace-deletion proposal REM-0002 is rejected. |
| 2026-11-29 21:34:50 | Scoped remediation REM-0003 is approved. |
| 2026-11-29 21:35:05 | `portal-api` image is corrected and rollout completes successfully. |
| Pending | Verify end-to-end login, ingress hostname intent, and sustained error rate before closure. |

## 4. Detection

Monitoring detected portal degradation at 14:03 IST, before the 14:05 customer
window in the ticket data. Correlation reduced 18 Customer Portal alerts to one
parent incident. Two `srv-fin-app-02` HighCPU alerts were excluded because CMDB
maps that CI to Finance Reporting.

## 5. 5 Whys

1. **Why was login unavailable or degraded?**
   `portal-api` had zero available replicas while `portal-web` routing and
   upstream health were unstable.

2. **Why did `portal-api` have no available replicas?**
   It repeatedly failed to pull `nginx:1.27-alpine-hotfx`.

3. **Why could an invalid image reference reach the deployed workload?**
   The release configuration contained no demonstrated gate proving the image
   existed and was pullable before activation.

4. **Why could a Service selector and ingress hostname regress independently?**
   **HYPOTHESIS:** Manifest review and deployment checks did not enforce
   selector-to-pod-label matching or validate the expected ingress hostname.

5. **Why did the evidence require human correction and correlation?**
   Alert symptoms were noisy, while release, CMDB, and configuration evidence
   lived in separate files. The capstone workflow successfully joined them, but
   these checks are not yet an enforced preventive control.

## 6. Contributing factors

- An unsupported or misspelled `portal-api` image tag reached the deployment.
- The supplied manifest contained `portal-web-v2` as a Service selector while
  pods used `portal-web`.
- The manifest and live ingress used `portal.exmaple-corp.local`.
- The capstone alerts were not individually sufficient to prove root cause;
  they required CMDB, manifest, logs, and cluster-state correlation.
- Remediation could not be considered complete until human approval and
  verification were recorded.

## 7. Corrective and preventive actions

| Action | Type | Owner team | Due date |
|---|---|---|---|
| Replace the invalid `portal-api` image with the approved supported tag in source control | CA | APP-PORTAL-L2 | TBD |
| Correct and permanently test the `portal-web` Service selector | CA | K8S-PLATFORM-L3 | TBD |
| Confirm and correct the expected ingress hostname in DNS/configuration | CA | APP-PORTAL-L2 | TBD |
| Add a pre-deployment image-pullability check to block unavailable tags | PA | Platform team | TBD |
| Validate Service selectors against deployment pod labels in CI | PA | Platform team | TBD |
| Add post-deployment checks for Ready replicas, endpoints, ingress host, HTTP status, and login smoke test | PA | APP-PORTAL-L2 | TBD |
| Preserve the approval-gated rollback command and update the source manifest before redeploy | PA | K8S-PLATFORM-L3 | TBD |
| Confirm timestamps and calculate P1 response/resolution SLA from the incident record | PA | Incident Management | TBD |

## 8. What went well

- Monitoring detected a coherent set of portal symptoms early.
- Correlation separated portal alerts from unrelated Finance Reporting alerts.
- Sanitisation detected a customer credential and a prompt-injection attempt.
- The Investigator remained read-only and treated injected log text as data.
- An unsafe proposal was rejected and the approval log preserves that decision.
- The scoped fix completed with `portal-api` 1/1 Ready and preserved
  `portal-web` endpoints.

## Review notes

- The source manifest still contains the planted faults; complete the permanent
  change before a future redeploy.
- Final closure requires an end-to-end login request and sustained health
  monitoring.
- No individual is blamed. Root-cause statements distinguish direct evidence
  from hypotheses.
