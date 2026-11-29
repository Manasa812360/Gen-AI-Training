# Customer Reply - CAP-INC-001

**Draft - approval required before sending**

We have restored the affected Customer Portal application workload after an approved
corrective change. The portal interface is now reachable through its available web
endpoints, and the supporting application component is running normally. We are
completing the end-to-end login check and monitoring service health before final
closure.

Please retry the portal. If you still receive an error, reply with the time of the
attempt and the exact error shown; do not include passwords or other credentials.
We will provide the next update within 15 minutes.

## Summary for Service Desk

- Symptom: Portal login returned HTTP 503, and report pages were slow.
- Scope: Customer Portal; multiple customer and internal reports.
- Urgency: P1 with active customer impact.
- Current state: `portal-api` rollout verified; `portal-web` retains two
  endpoints. End-to-end customer verification remains open.
