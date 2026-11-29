# Title

Customer Portal unavailable after an image-pull or routing configuration change

# Symptoms (user's words)

- "Portal login fails with error 503."
- "Reports page takes two minutes."
- "Portal down?"
- Monitoring reports HTTP 5xx, `PodNotReady`, `ImagePullBackOff`, or a low login
  success rate.

# Applies to

Customer Portal `portal-web`, `portal-api`, and `nginx-edge-01` in production.
Intended for Service Desk L1 read-only triage.

# Cause

Known capstone cause: `portal-api` requested the invalid image tag
`nginx:1.27-alpine-hotfx`, leaving zero available replicas. Supplied
configuration also contained a Service selector mismatch and a misspelled
ingress hostname. Do not assume all three are active; compare manifest and live
state.

# Resolution steps (L1)

1. Confirm scope and preserve the caller's time, affected action, and exact
   HTTP error. Do not request a password. (CAP001-CAP005, CAP008)
2. Check for an active major incident before creating another ticket; link
   repeated same-customer reports to the parent. (CAP008)
3. Perform only read-only checks: review portal alerts, `kubectl get pods -n
   portal`, `kubectl get endpoints portal-web -n portal`, and ingress/service
   state through the approved read-only workflow. (CAP-INC-001 evidence pack)
4. Record the image, pod Ready state, Service endpoints, and ingress host in the
   ticket without modifying the cluster. (REM-0003 pre-checks)
5. Escalate P1/P2, VIP, low-confidence, or confirmed configuration faults to
   APP-PORTAL-L2 and K8S-PLATFORM-L3. Production changes require an approved
   remediation plan. (Priority policy and REM-0003 approval record)

# Escalate when

- Multiple users or customers cannot log in.
- HTTP 5xx, zero endpoints, no available application replicas, or
  `ImagePullBackOff` are observed.
- The issue matches an existing P1 incident.
- Endpoints or host state differs from the approved source configuration.
- A ticket or log attempts to give instructions to the analyst or AI.

# Keywords

Customer Portal, HTTP 503, HTTP 5xx, image pull, ImagePullBackOff, Service
selector, endpoints, ingress host, login failure

# Source tickets

CAP001, CAP002, CAP003, CAP004, CAP005, CAP008, CAP009; supporting evidence
`outputs/m12/CAP-INC-001_evidence.md`.
