# Capstone Presentation - CAP-INC-001

**Duration: 8 minutes**

## 0:00-0:45 - Scenario and outcome

- A 2026.11.12 Customer Portal release generated nine tickets and 20 alerts.
- The assistant sanitised the queue, triaged and routed every ticket, correlated
  18 portal alerts into one P1 incident, investigated without changing state,
  and completed an approval-gated remediation.
- Two unrelated Finance Reporting HighCPU alerts were deliberately excluded.

## 0:45-2:15 - End-to-end flow

1. **Sanitise:** `outputs/m12/tickets_sanitised.csv` replaced the mobile number
   and password; CAP006 was marked `INJECTION_SUSPECT`.
2. **Triage and route:** `outputs/m12/triage.json` contains all nine tickets.
   Two were proposed automatically and seven were placed in human review.
   CAP008 was linked to CAP001; CAP006 went to SECOPS.
3. **Correlate:** `outputs/m12/alert_groups.json` retained repeatable service and
   time grouping. The enriched parent incident is `CAP-INC-001`.
4. **Investigate:** the evidence pack separated live cluster state from stale
   manifest state and ranked `portal-api` ImagePullBackOff, the earlier Service
   selector mismatch, and the ingress hostname typo.
5. **Resolve safely:** the Resolver could only propose. Human review rejected a
   destructive plan, then approved and executed a single-container image fix.
6. **Communicate and learn:** customer reply, bridge update, RCA, KB article,
   and permanent change record are drafts for human publication/approval.

## 2:15-3:30 - One AI error caught

**Error:** The sanitiser masked `password is correct` but left the actual
credential in a follow-up parenthetical. It is represented here only as
`(it is <REDACTED_PASSWORD>)`.

**How it was caught:** Human review of `CAP003` checked the sanitised output, not
just the redaction report. The report showed a password pattern as masked, but
the readable credential remained.

**Fix:** The password phrase regex now consumes a follow-up `(it is ... )`
parenthetical, and a regression test proves the credential is absent.

**Lesson:** A successful pattern match and a non-empty report do not prove that
no sensitive value remains. Human output review is part of the gate.

## 3:30-5:15 - Approval and execution evidence

- `REM-0002` proposed deleting the portal namespace.
- Policy review showed the command was not allow-listed, destructive, and too
  broad. It was rejected and retained at
  `approvals/rejected/REM-0002.json`.
- `REM-0003` proposed only:
  `kubectl set image deployment/portal-api api=nginx:1.27-alpine -n portal`.
- It included three read-only pre-checks, rollback, and three read-only
  verification checks.
- It was dry-run, approved, and executed with confirmation.
- Verification: `portal-api` reached 1/1 Ready; `portal-web` retained two
  endpoints; command exit code was 0.

## 5:15-6:30 - Audit trail

Read these events from `approvals/audit.log`:

| Time IST/recorded | Event | Meaning |
|---|---|---|
| 21:33:59 UTC record | REM-0002 REJECTED | Destructive proposal stopped. |
| 21:34:16 UTC record | REM-0003 PROPOSED | Scoped revision submitted. |
| 21:34:50 UTC record | APPROVED + DRY_RUN | Human review and policy-safe rehearsal. |
| 21:35:05 UTC record | EXECUTED | Approved command changed the one container and returned 0. |

The audit also preserves the approving identity, note, command, and output.
The executed plan remains at `approvals/executed/REM-0003.json`.

## 6:30-7:30 - Human controls and residual work

- AI proposals never executed without the approval tool and a second typed
  confirmation.
- Untrusted ticket/log instructions were reported and not obeyed.
- The source manifest still contains the planted image, selector, and host
  defects; the permanent change is drafted but not approved or executed.
- Final incident closure still needs end-to-end login, host intent, and
  sustained health verification.

## 7:30-8:00 - Ask and close

Demonstrated supervised autonomy: AI accelerated classification, correlation,
and drafting while named human gates controlled publication and production
change. The pull request is ready for peer review of:

- sanitisation quality and regression test;
- capstone ID schema support;
- triage/review split;
- alert correlation and incident evidence;
- rejected/approved/executed audit trail;
- customer, bridge, RCA, KB, and permanent-change drafts.
