# Alert Investigation: 5XXPercentagePerAPI

**Investigation ID**: inv-2026-12-07-553c2c16
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-07T11:08:37.001Z
**Status**: delivering

## Root Cause

**Summary**: Suspected IAM permission regression affecting Cloud Tasks creation for scheduled sends. Slack reports and local code support plausibility, but two independent sources do not establish the incident-specific causal chain from permission denial to route-level 5XX. PR #737 causation, delivery impact and recovery remain unverified.
**Confidence**: low
**Category**: suspected_iam_permission_regression

## Triage

**Primary Anomaly**: error_spike
**Details**: Alert-reported 5XX rate is 1.22177% against a 1% threshold for POST /conversations/messages on conversations-frontend-external-api; absolute errors and baseline remain unverified. Slack attributes scheduled-send failures to Cloud Tasks iam.serviceAccounts.actAs denials following IAM PR #737 and reports recovery, but incident windows differ. Metrics, logs and Kubernetes checks were blocked. No historical candidate matches this reported mechanism; Gmail delivery failures concern a different route.
**Anomalous**: Yes
**Deep Dive Direction**: YES — The Cloud Tasks IAM-denial direction remains plausible, but root cause is unverified. The current IAM binding supports remediation configuration, not incident causation or recovery.

Need incident-time service-scoped denial logs and caller identity; PR #737’s applied changes and timestamps; deployed code/configuration; exact-route error/request counts; reconciled incident windows and successful post-recovery task creation.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Slack incident threads | Teams attribute scheduled-send errors to Cloud Tasks actAs denials after IAM PR #737 and report recovery. Repeated RCA text is not independent confirmation. | ✓ |
| Local application and dependency code | Scheduled sends use Cloud Tasks, and creation failures can produce HTTP 500. This supports the proposed mechanism, but deployed code and incident-time failures are unverified. Pub/Sub fallback may still schedule messages. | ✓ |
| Grafana, application logs and Kubernetes | Checks were blocked; no independent evidence connects IAM denials to the exact-route error rate or confirms recovery. Agreement is unassessed. | ✗ |
| IAM configuration and PR #737 | Current bindings establish configuration only. Historical permissions, deployed caller identity and PR application timing remain unverified. | ✗ |

### Discrepancies
- Conversations reports 16:28–17:12 IST; Platform reports 16:56–17:15 IST. The 16:38:37 alert precedes Platform's reported onset by 17m23s.
- The alert reports 1.22177% 5XX; Slack reports approximately 1.8% peak. Aggregation windows, absolute error counts and baseline are unknown.
- HTTP 500 does not establish failed eventual delivery because the library attempts Pub/Sub fallback. Blanket rescheduling could duplicate messages.
- Falsification remains incomplete: dependency usage is supported locally, but incident-scoped denial timing, deployed identity and error-volume correlation were not verified. Absent or noncorrelating denials would weaken the IAM hypothesis.

## Deep Dive Findings

{
  "status": "partially_verified",
  "root_cause_confidence": "low",
  "summary": "Local source supports Cloud Tasks creation failures producing scheduled-send HTTP 500s. Incident-time IAM denial, PR #737 causation and recovery remain unverified.",
  "new_findings": [
    {
      "finding": "GitHub CLI access to PR #737 is blocked by GoHighLevel's IP allow list.",
      "impact": "Applied changes and Terraform timestamps remain unavailable.",
      "url": "https://github.com/GoHighLevel/infrastructure-as-a-code/pull/737"
    },
    {
      "finding": "Scheduled-send code catches Cloud Tasks creation failures and throws HTTP 500 with canonical code SCHEDULED_MSG_CLOUD_TASK_FAILED.",
      "source": "apps/conversations/src/models/firestore/message.ts:4385",
      "local_commit": "5c038e5c0e7395b11222bcf019246b16391c286c",
      "limitation": "Deployed revision and incident error remain unknown."
    },
    {
      "finding": "The installed Cloud Tasks library attempts Pub/Sub fallback before rethrowing in non-development mode.",
      "source": "node_modules/@platform-core/cloudtask/dist/cloudTask.js:336",
      "correction": "The application-level throw does not bypass library fallback. My intermediate statement implying otherwise was incorrect.",
      "impact": "HTTP 500 does not establish that scheduling ultimately failed; fallback publication and processing require verification."
    },
    {
      "finding": "The library sets an OIDC service-account identity; its production default is cloud-task-api-call@highlevel-backend.iam.gserviceaccount.com.",
      "limitation": "This is local dependency evidence, not proof of deployed configuration or caller identity."
    }
  ],
  "timeline": {
    "conversations_reported_ist": "2026-12-07 16:28–17:12",
    "platform_reported_ist": "2026-12-07 16:56–17:15",
    "alert_ist": "2026-12-07 16:38:37",
    "assessment": "Windows remain unreconciled. The alert precedes Platform's reported onset by 17m23s."
  },
  "route_metrics": {
    "route": "POST /conversations/messages",
    "app": "conversations-frontend-external-api",
    "alert_reported_5xx_percent": 1.2217697149203997,
    "absolute_errors": null,
    "total_requests": null,
    "baseline": null,
    "recovery_verified": false
  },
  "log_queries_used": [],
  "log_explorer_urls": [],
  "limitations": [
    "Production logging guidance routes queries to ClickStack; no native ClickStack connector is available. No incident logs were retrieved this pass.",
    "Recent SQLite investigation records yielded no corroborating incident-time evidence.",
    "Previous current-IAM verification establishes configuration only, not historical permissions or recovery."
  ],
  "required_evidence": [
    "Service-scoped actAs denial logs with caller identity and affected message IDs across 16:28–17:15 IST.",
    "PR #737 applied IAM delta and correction timestamps.",
    "Exact-route counts and successful task creation after 17:15 IST.",
    "Per-message fallback processing, active tasks and delivery status before rescheduling."
  ]
}

## Evidence

### Related incidents
- [Alert RCA reports scheduled-message failures and recovery — 7 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796645412311449)
- [Platform war room confirms Cloud Tasks permission incident — 7 Dec](https://gohighlevel.slack.com/archives/CMNNHMQUU/p1796642890299179)
- [IAM migration announcement identifies production PR #737](https://gohighlevel.slack.com/archives/C07JM1DA9K3/p1796585208501829)
- [Related storage-purge 5XX alert #142331 — 7 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796642016636719)
- [Related send-message SLO fast-burn alert #142332 — 7 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796642017200809)
- [Conversations production build #1777 succeeded — 14:41 IST](https://gohighlevel.slack.com/archives/G01FL9T6UGL/p1796634663359649)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 769.0s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 37.2s | ✗ grafana: unknown |
| grafana-worker | worker | 69.1s | ✓ |
| kubectl-worker | worker | 97.8s | ✓ |
| log-explorer-worker | worker | 52.9s | ✓ |
| slack-worker | worker | 85.4s | ✓ |
| triage | worker | 17.9s | ✓ |
| triage_llm_ranking | decision | 38.1s | ✓ |
| deep_dive_pass_1 | worker | 112.8s | ✓ |
| follow_up_check | decision | 14.1s | ✓ |
| deep_dive_pass_2 | worker | 100.6s | ✓ |
| follow_up_check | decision | 13.9s | ✓ |
| deep_dive_pass_3 | worker | 107.2s | ✓ |
| cross_validation | worker | 22.1s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IVN997KCQHNUX|#142318 5XXPercentagePerAPI>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=10727950922855835787&alert_id=15024162950465616574|source>*) app: conversations-frontend-external-api route: /conversations/messages method: POST summary: 5XX Error Rate Above Threshold - Per API logs_link: <https://hyperdx.platform.prd.msgsndr.net/dashboards/6abc04ea06e1c8259f0f477e?view=developer&source=6aa77741acd7321c4deda7ba&where=container_name%253A%2522conversations-frontend-external-api%2522%2520AND%2520http_status%253A%255B500%2520TO%2520%252A%255D&select=timestamp%252C%2520deployment_name%252C%2520log_level%252Clog&whereLanguage=lucene&filters=%255B%255D&orderBy=timestamp%2520DESC&from=&to=&isLive=true&liveInterval=1800000&refreshFrequency=10000&mode=results&denoise=false&granularity=auto|here> threshold: 1% current_value: 1.2217697149203997 dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&from=now-15m&to=now&viewPanel=14&var-container=conversations-frontend-external-api|here> :package: Showing the last alert only out of 2 total. Visit <https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IVN997KCQHNUX|the plugin page> to see them all. *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IVN997KCQHNUX|#142318 5XXPercentagePerAPI>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=10727950922855835787&amp;alert_id=15024162950465616574|source>*) app: conversations-frontend-external-api route: /conversations/messages method: POST summary: 5XX Error Rate Above Threshold - Per API logs_link: <https://hyperdx.platform.prd.msgsndr.net/dashboards/6abc04ea06e1c8259f0f477e?view=developer&amp;source=6aa77741acd7321c4deda7ba&amp;where=container_name%253A%2522conversations-frontend-external-api%2522%2520AND%2520http_status%253A%255B500%2520TO%2520%252A%255D&amp;select=timestamp%252C%2520deployment_name%252C%2520log_level%252Clog&amp;whereLanguage=lucene&amp;filters=%255B%255D&amp;orderBy=timestamp%2520DESC&amp;from=&amp;to=&amp;isLive=true&amp;liveInterval=1800000&amp;refreshFrequency=10000&amp;mode=results&amp;denoise=false&amp;granularity=auto|here> threshold: 1% current_value: 1.2217697149203997 dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&amp;from=now-15m&amp;to=now&amp;viewPanel=14&amp;var-container=conversations-frontend-external-api|here> :package: Showing the last alert only out of 2 total. Visit <https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IVN997KCQHNUX|the plugin page> to see them all.
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-07T12:36:15.477Z*