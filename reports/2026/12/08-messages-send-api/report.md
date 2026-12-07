# Alert Investigation: 5XXPercentagePerAPI

**Investigation ID**: inv-2026-12-07-66f1d360
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-07T19:09:46.576Z
**Status**: delivering

## Root Cause

**Summary**: Root cause remains unconfirmed. A labeled container ERROR surge is supported, but no two independent sources establish the mechanism causing the reported route-level 5xx. Cloud Tasks IAM is only a hypothesis pending exact-route counts, traces, caller identity and deployed revision/IAM timing.
**Confidence**: low
**Category**: unknown

## Triage

**Primary Anomaly**: error_spike
**Details**: Layer 1 reports container ERROR volume rising from 0–36/min before 00:30 IST to 632/min at 00:45 IST on December 8. The reported 3.74% 5xx affects POST /conversations/messages on conversations-messages-send-api; absolute request/error counts remain unavailable. Histogram attribution needs verification because requestedContainerSeriesCount is 0 despite reported counts. Logs, Grafana, Kubernetes and Slack access were blocked; root cause remains unconfirmed.
**Anomalous**: Yes
**Deep Dive Direction**: YES — The triage direction remains valid, but Cloud Tasks is only a conditional hypothesis; root cause is unconfirmed.

Need incident logs/traces and exact-route request/5xx counts for December 8, 00:30–00:50 IST on `web-users-servers-usc1-prd-cluster`, plus deployed revision and IAM-change timing. Correlate scheduled-send failures with task-creation denials and caller identity; if absent, investigate provider errors and account concentration.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Cloud Monitoring / deep dive | Explicit labels confirm 621 ERROR entries in the affected cluster at 00:45–00:46 IST and 11 in another cluster. This verifies container-level errors, not route-specific 5xx or Cloud Tasks causation. | ✓ |
| Grafana / supplied alert | The alert reports 3.7376% 5xx for POST /conversations/messages. Absolute counts and live metrics were unavailable; causal agreement cannot be established. | ✗ |
| Application logs, Kubernetes and Slack | Access failed. No independent evidence establishes error signatures, pod health, deployment timing or IAM changes. | ✗ |
| Historical SQLite candidate | Cloud Tasks permission-denial correlation and PR #737 causation were explicitly unverified; the candidate provides no independent confirmation. | ✗ |

### Discrepancies
- Layer 1 histogram attribution was ambiguous; the deep dive resolved labels for the peak. Both checks use Cloud Monitoring and are not independent sources.
- The 00:45 IST error peak follows the 00:39:46 IST alert by over five minutes; peak coincidence cannot establish causation.
- Declining container ERROR counts do not prove route recovery. Request volume and absolute 5xx counts remain unknown.
- False skew and infrastructure flags and empty Kubernetes arrays represent unavailable checks, not ruled-out conditions.
- Falsification remains incomplete: verify the deployed route uses Cloud Tasks and match incident 5xx traces to task-creation denials. Successful task creation or unrelated failure signatures would contradict IAM attribution.
- The supplied Log Explorer URL was not verified, omits the affected cluster and assumes route text appears in jsonPayload.message.

## Deep Dive Findings

{
  "status": "partially_verified",
  "root_cause": null,
  "confidence": "low",
  "app": "conversations-messages-send-api",
  "route": "POST /conversations/messages",
  "cluster": "web-users-servers-usc1-prd-cluster",
  "window_ist": "2026-12-08 00:30–00:50",
  "findings": [
    {
      "finding": "Histogram attribution independently verified this pass.",
      "evidence": "Cloud Monitoring returned explicit container and cluster labels. The affected cluster recorded 621 ERROR entries during 00:45–00:46 IST; the other cluster recorded 11, confirming the combined 632.",
      "limitation": "Container log entries are not HTTP request or 5xx counts."
    },
    {
      "finding": "The affected cluster's ERROR surge subsided within the window.",
      "evidence": "Counts fell from 621 to 471, 108, 9 and 3 in successive one-minute buckets starting at 00:45 IST.",
      "limitation": "This does not establish route recovery or its cause."
    },
    {
      "finding": "Cloud Tasks IAM attribution remains unconfirmed.",
      "evidence": "SQLite candidate inv-2026-12-07-553c2c16 explicitly records low confidence and unverified permission-denial correlation and PR #737 causation."
    }
  ],
  "route_counts": {
    "requests": null,
    "http_5xx": null,
    "alert_reported_percentage": 3.7376416686761544,
    "independently_verified": false
  },
  "deployed_revision": null,
  "iam_change_timing": null,
  "caller_identity": null,
  "provider_failures": null,
  "account_concentration": null,
  "monitoring_query_used": {
    "filter": "metric.type=\"logging.googleapis.com/log_entry_count\" AND resource.type=\"k8s_container\" AND resource.labels.container_name=\"conversations-messages-send-api\" AND metric.labels.severity=\"ERROR\"",
    "start": "2026-12-07T19:00:00Z",
    "end": "2026-12-07T19:20:00Z",
    "alignment": "ALIGN_SUM, 60s",
    "reducer": "REDUCE_SUM",
    "group_by": [
      "resource.labels.container_name",
      "resource.labels.cluster_name"
    ],
    "pagination_complete": true
  },
  "log_queries_used": [
    {
      "query": "protoPayload.methodName:\"SetIamPolicy\" timestamp>=\"2026-12-07T17:00:00Z\" timestamp<=\"2026-12-07T19:20:00Z\"",
      "project": "highlevel-backend",
      "limit": 5,
      "result": "PERMISSION_DENIED: Permission denied for all log views"
    }
  ],
  "log_explorer_urls": [],
  "blockers": [
    "HyperDX and the migrated Grafana host both timed out.",
    "No native ClickStack or browser connector is available in this executor.",
    "Outside-sandbox connectivity retry was rejected with 'approval request failed'; no further reason was provided."
  ],
  "next_action": "Retrieve exact-route counts and incident traces through production ClickStack/Grafana. Match scheduled-send 500s to task-creation denials and caller identity, then verify deployed revision and IAM timing. If unmatched, inspect provider failures and account concentration.",
  "production_changes_made": false
}

## Evidence

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.type%3D%22k8s_container%22%0Aresource.labels.container_name%3D%22conversations-messages-send-api%22%0Aseverity%3E%3DERROR%0AjsonPayload.message%3D~%22%2Fconversations%2Fmessages%22;timeRange=2026-12-07T19%3A10%3A00Z%2F2026-12-07T19%3A20%3A00Z?project=highlevel-backend)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 733.1s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 37.2s | ✗ grafana: unknown, slack: unknown |
| grafana-worker | worker | 64.2s | ✓ |
| kubectl-worker | worker | 76.2s | ✓ |
| log-explorer-worker | worker | 69.1s | ✓ |
| slack-worker | worker | 59.6s | ✓ |
| triage | worker | 16.6s | ✓ |
| triage_llm_ranking | decision | 37.9s | ✓ |
| deep_dive_pass_1 | worker | 119.4s | ✓ |
| follow_up_check | decision | 13.5s | ✓ |
| deep_dive_pass_2 | worker | 92.9s | ✓ |
| follow_up_check | decision | 14.3s | ✓ |
| deep_dive_pass_3 | worker | 107.5s | ✓ |
| cross_validation | worker | 24.6s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/INKIK7ZTYP5HK|#142427 5XXPercentagePerAPI>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=10727950922855835787&alert_id=3568738954408293805|source>*) app: conversations-messages-send-api route: /conversations/messages method: POST summary: 5XX Error Rate Above Threshold - Per API logs_link: <https://hyperdx.platform.prd.msgsndr.net/dashboards/6abc04ea06e1c8259f0f477e?view=developer&source=6aa77741acd7321c4deda7ba&where=container_name%253A%2522conversations-messages-send-api%2522%2520AND%2520http_status%253A%255B500%2520TO%2520%252A%255D&select=timestamp%252C%2520deployment_name%252C%2520log_level%252Clog&whereLanguage=lucene&filters=%255B%255D&orderBy=timestamp%2520DESC&from=&to=&isLive=true&liveInterval=1800000&refreshFrequency=10000&mode=results&denoise=false&granularity=auto|here> threshold: 1% current_value: 3.7376416686761544 dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&from=now-15m&to=now&viewPanel=14&var-container=conversations-messages-send-api|here> :package: Showing the last alert only out of 2 total. Visit <https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/INKIK7ZTYP5HK|the plugin page> to see them all. *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/INKIK7ZTYP5HK|#142427 5XXPercentagePerAPI>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=10727950922855835787&amp;alert_id=3568738954408293805|source>*) app: conversations-messages-send-api route: /conversations/messages method: POST summary: 5XX Error Rate Above Threshold - Per API logs_link: <https://hyperdx.platform.prd.msgsndr.net/dashboards/6abc04ea06e1c8259f0f477e?view=developer&amp;source=6aa77741acd7321c4deda7ba&amp;where=container_name%253A%2522conversations-messages-send-api%2522%2520AND%2520http_status%253A%255B500%2520TO%2520%252A%255D&amp;select=timestamp%252C%2520deployment_name%252C%2520log_level%252Clog&amp;whereLanguage=lucene&amp;filters=%255B%255D&amp;orderBy=timestamp%2520DESC&amp;from=&amp;to=&amp;isLive=true&amp;liveInterval=1800000&amp;refreshFrequency=10000&amp;mode=results&amp;denoise=false&amp;granularity=auto|here> threshold: 1% current_value: 3.7376416686761544 dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&amp;from=now-15m&amp;to=now&amp;viewPanel=14&amp;var-container=conversations-messages-send-api|here> :package: Showing the last alert only out of 2 total. Visit <https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/INKIK7ZTYP5HK|the plugin page> to see them all.
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-07T23:33:21.878Z*