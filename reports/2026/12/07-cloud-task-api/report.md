# Alert Investigation: Unknown

**Investigation ID**: inv-2026-12-07-22c5dbaa
**Workload**: cloud-task-api-call
**Container**: cloud-task-api-call
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-07T11:47:24.385Z
**Status**: delivering

## Root Cause

**Summary**: A missing replacement actAs grant during an IAM migration plausibly blocked Cloud Tasks creation across services. Metrics confirm the error surge and Slack reports the proposed mechanism, but two independent sources do not establish the causal chain. Current IAM grants are consistent with remediation; neither historical causation nor customer recovery is confirmed.
**Confidence**: low
**Category**: suspected_iam_permission_regression

## Triage

**Primary Anomaly**: error_spike
**Details**: On December 7 at 16:28 IST, 37 containers exceeded the worker's error-spike threshold; aggregate errors increased from 59,888/min to 103,967/min, reaching 1,217,003/min at 16:32 IST. Slack reports shared iam.serviceAccounts.actAs denials involving the cloud-task-api-call service account following an IAM migration associated with PR #737. Permission errors and the causal IAM change remain independently unverified. None of the historical candidates matches this mechanism.
**Anomalous**: Yes
**Deep Dive Direction**: YES — The triage direction remains correct: an IAM-related scheduled-task creation failure is plausible, but causation is unverified.

Need PR #737’s diff and apply records, historical IAM audit logs showing removed and corrective grants, and caller-specific permission-denial logs correlated with the error spike and successful task creation. Confirm incident-time deployed code and service-account overrides. Failed-request reconciliation and delivery receipts are also needed to verify recovery and customer impact.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Cloud Monitoring | Confirms a cross-service ERROR surge on December 7 at 16:28 IST, with 37 containers exceeding the spike threshold. Does not identify permission denials or prove an IAM cause. | ✓ |
| Slack incident threads | Participants report actAs denials following the IAM migration associated with PR #737 and recovery after a platform fix. These are reported observations, not independently verified causation. | ✓ |
| Live IAM policy and local source | Current serviceAccountUser grant and Cloud Tasks configuration support the proposed mechanism, but do not establish incident-time grants, deployed code or failed caller identities. Per-request identity overrides limit attribution. | ✓ |
| Grafana, Kubernetes, application logs and IAM audit logs | Unavailable because of connectivity or access restrictions; cannot independently confirm the causal chain or recovery. | ✗ |

### Discrepancies
- Conversations reports impact during 16:28–17:12 IST; platform reports 16:56–17:15 IST.
- cloud-task-api-call is a service account; a corresponding Kubernetes workload was not established.
- Aggregate ERROR counts do not quantify actAs denials, failed tasks or failed customer messages; cross-service timing alone does not prove an infrastructure cause.
- Falsification remains incomplete: verify affected callers used this identity and permission-denial volume rose with the anomaly. Unrelated errors or unaffected caller permissions would weaken the hypothesis.
- PR #737's diff/apply history, historical IAM changes, successful task creation and reconciliation of failed requests remain unverified.

## Deep Dive Findings

{
  "status": "partially_verified",
  "summary": "Current IAM bindings support the reported remediation, but PR #737 causation, incident-time permissions and customer recovery remain unverified.",
  "new_findings": [
    {
      "finding": "The live policy on cloud-task-api-call@highlevel-backend.iam.gserviceaccount.com includes an unconditional roles/iam.serviceAccountUser binding for default-crm-conversations@highlevel-backend.iam.gserviceaccount.com.",
      "evidence": "gcloud iam service-accounts get-iam-policy returned successfully.",
      "limitation": "Current policy does not establish when this grant was added, whether it was absent during the incident, or which identity made failed requests."
    },
    {
      "finding": "PR #737 remains inaccessible through both available GitHub access paths.",
      "evidence": {
        "connector": "HTTP 404",
        "gh_cli": "GoHighLevel organization IP allowlist rejected the current IP.",
        "local_checkout": "HEAD 777fdeeb5cca0f6b83b7bed0f8507c735680b04a is dated January 28, 2026."
      },
      "url": "https://github.com/GoHighLevel/infrastructure-as-a-code/pull/737",
      "limitation": "Diff, merge details and Terraform apply records were not obtained."
    },
    {
      "finding": "Local Cloud Tasks code supports both CLOUD_TASK_SERVICE_ACCOUNT configuration and a per-request extras.serviceAccountEmail override.",
      "evidence": [
        "marketplace-backend/node_modules/@platform-core/cloudtask/src/cloudTaskConfig.ts:40",
        "marketplace-backend/node_modules/@platform-core/cloudtask/src/cloudTask.ts:183"
      ],
      "limitation": "Incident-time deployed code and effective overrides remain unknown; the default identity cannot establish every affected caller."
    }
  ],
  "causation": {
    "confidence": "low",
    "assessment": "The IAM migration remains a plausible trigger. Current grants are consistent with the reported fix but cannot prove the historical removal-and-restoration sequence.",
    "counterevidence": "Caller overrides prevent attributing every fleet error to this service account. Aggregate ERROR counts are not counts of permission denials or failed customer messages."
  },
  "recovery": {
    "successful_task_creation_verified": false,
    "failed_requests_reconciled": false,
    "delivery_receipts_verified": false,
    "assessment": "Reported service recovery does not establish replay or delivery of requests that previously failed."
  },
  "log_queries_used": [
    {
      "project": "highlevel-backend",
      "query": "log_id(\"cloudaudit.googleapis.com/activity\") (protoPayload.methodName:\"UpdateRole\" OR protoPayload.methodName:\"SetIamPolicy\") timestamp>=\"2026-12-07T10:20:00Z\" timestamp<=\"2026-12-07T12:00:00Z\"",
      "limit": 5,
      "result": "PERMISSION_DENIED: Permission denied for all log views"
    }
  ],
  "log_explorer_urls": [
    {
      "url": "https://console.cloud.google.com/logs/query;query=log_id%28%22cloudaudit.googleapis.com%2Factivity%22%29%20%28protoPayload.methodName%3A%22UpdateRole%22%20OR%20protoPayload.methodName%3A%22SetIamPolicy%22%29;timeRange=2026-12-07T10%3A20%3A00Z%2F2026-12-07T12%3A00%3A00Z?project=highlevel-backend",
      "status": "Access denied; not verified evidence."
    }
  ],
  "remaining_evidence": [
    "PR #737 diff and apply records, plus timestamped removed and corrective IAM grants.",
    "ClickStack caller-specific denials and successful CreateTask results across 16:28–17:15 IST; no ClickStack connector is available in this executor.",
    "Incident deployment image, caller identity and service-account overrides.",
    "Failed request IDs reconciled with recreated tasks, callbacks and delivery receipts."
  ],
  "changes_made": false
}

## Evidence

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.type%3D%22k8s_container%22%0Aseverity%3E%3DERROR%0A%22iam.serviceAccounts.actAs%22%0A%22cloud-task-api-call%40highlevel-backend%22;timeRange=2026-12-07T10%3A53%3A00Z%2F2026-12-07T11%3A47%3A24Z?project=highlevel-backend)

### Related incidents
- [IAM migration announcement identifies production PR #737](https://gohighlevel.slack.com/archives/C07JM1DA9K3/p1796585208501829)
- [Platform war room reports IAM-related failure and resolution](https://gohighlevel.slack.com/archives/CMNNHMQUU/p1796642890299179)
- [Conversations RCA reports recovery after 17:12 IST](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796645412311449)
- [RevEx backlog alert reports identical actAs denial](https://gohighlevel.slack.com/archives/C0A2GMKEJBC/p1796642196368519)
- [Conversations production pipeline succeeded at 14:41 IST](https://gohighlevel.slack.com/archives/G01FL9T6UGL/p1796634663359649)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 772.9s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 72.0s | ✗ grafana: unknown |
| grafana-worker | worker | 69.5s | ✓ |
| kubectl-worker | worker | 75.9s | ✓ |
| log-explorer-worker | worker | 88.2s | ✓ |
| slack-worker | worker | 83.3s | ✓ |
| triage | worker | 17.6s | ✓ |
| triage_llm_ranking | decision | 32.0s | ✓ |
| deep_dive_pass_1 | worker | 110.3s | ✓ |
| follow_up_check | decision | 12.7s | ✓ |
| deep_dive_pass_2 | worker | 95.0s | ✓ |
| follow_up_check | decision | 13.5s | ✓ |
| deep_dive_pass_3 | worker | 80.3s | ✓ |
| cross_validation | worker | 22.8s | ✓ |

## Alert Context

```
||RCA: alerts #142318, #142331, #142332 (conversations, prod) 1. From 16:28 IST, every attempt to create a Cloud Task failed with a permission error: `iam.serviceAccounts.actAs` denied on `cloud-task-api-call@highlevel-backend`. 2. The same error showed up in about 20 services within the same minute, including calendars, payments and workflows, and in more than 50 by 17:00 IST. 3. Scheduled messages failed with a 500, and errors on the send message route peaked at about 1.8% between 16:30 and 16:40 IST. Regular sends were not affected. 4. Live chat inactivity follow-ups failed to schedule. Visitors saw no error. 5. Message clean-up jobs failed only when they tried to reschedule themselves. Those errors stopped at 17:06 IST, and clean-ups that didn’t need rescheduling kept working. 6. No conversations deploy or code change happened around 16:28 IST. 7. The permission errors were still showing in our logs at 17:10 IST. RCA: alerts , , (conversations, prod) From 16:28 IST, every attempt to create a Cloud Task failed with a permission error: iam.serviceAccounts.actAs denied on cloud-task-api-call@highlevel-backend . The same error showed up in about 20 services within the same minute, including calendars, payments and workflows, and in more than 50 by 17:00 IST. Scheduled messages failed with a 500, and errors on the send message route peaked at about 1.8% between 16:30 and 16:40 IST. Regular sends were not affected. Live chat inactivity follow-ups failed to schedule. Visitors saw no error. Message clean-up jobs failed only when they tried to reschedule themselves. Those errors stopped at 17:06 IST, and clean-ups that didn’t need rescheduling kept working. No conversations deploy or code change happened around 16:28 IST. The permission errors were still showing in our logs at 17:10 IST.
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-07T12:46:15.387Z*