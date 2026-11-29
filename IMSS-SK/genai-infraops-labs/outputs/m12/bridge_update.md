# Major Incident Bridge Update - CAP-INC-001

**As at 2026-11-29 21:35 (lab execution time; draft for Incident Manager review)**

- **Status:** Mitigating
- **Customer impact:** Customer Portal login and portal pages were unavailable or
  degraded. Final customer-side validation remains to be completed.
- **What we know:** Eighteen related alerts showed edge HTTP 5xx errors,
  `portal-web` unready symptoms, `portal-api` image-pull failures, and low login
  success. The active `portal-api` deployment used an invalid image tag. A
  previous Service selector mismatch was corrected in the live cluster. The
  ingress hostname is also misspelled.
- **Actions in progress:** APP-PORTAL-L2 — complete end-to-end login and host
  routing checks; Platform support — prepare the permanent manifest and release
  validation change.
- **Decisions taken:** REM-0002 was rejected because it proposed destructive
  namespace deletion. REM-0003 was reviewed, approved, and executed successfully.
  `portal-api` is 1/1 Ready; `portal-web` retains two endpoints.
- **Next update at:** 21:50.

**Customer-safe status-page version:** We have applied an approved corrective
change and the portal's supporting workloads are now running. We are completing
end-to-end checks before confirming full service restoration; the next update
will be at 21:50.
