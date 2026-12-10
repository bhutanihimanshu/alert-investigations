# Alert Investigation: Unknown

**Investigation ID**: inv-2026-12-10-44d71269
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: servers-usc1-prd-cluster
**Channel**: slack
**Detected**: 2026-12-10T17:37:42.504Z
**Status**: delivering

## Root Cause

**Summary**: Undetermined. Slack reports concurrent reporting API latency and errors, but metrics, logs and traces are unavailable. Firestore overload, Elasticsearch latency and IAM waits remain unsupported hypotheses. Restore read-only access and correlate route counts, server/dependency spans and pod metrics for 22:37–23:13 IST before attributing cause or recommending a production change.
**Confidence**: low
**Category**: unknown

## Triage

**Primary Anomaly**: error_spike
**Details**: Slack reports email aggregate 5XX at 2.25% alongside 120s latency on both email and messages aggregate routes at 23:07 IST on 10 Dec. Actual workload: conversations-reporting-api, not CRM-conversations. Metrics and logs remain unverified; unavailable results do not establish healthy resources or absent errors.
**Anomalous**: Yes
**Deep Dive Direction**: YES — more data is needed. Investigating conversations-reporting-api remains correct, but Firestore overload is unproven; Elasticsearch latency and IAM waits remain alternatives.

Restore Grafana access and collect route-level error/request counts, latency distributions, production ClickHouse logs, affected request parameters, and request-linked dependency traces for 17:07–17:43 UTC. Verify the deployed revision, Firestore errors/RPC waits, per-pod CPU, event-loop lag, and cross-service impact.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Slack | Reports concurrent 120s latency on email and messages aggregate routes and 2.25% email aggregate 5XX at 23:07 IST. Threads contain no diagnosis or recovery confirmation. | ✓ |
| Grafana | Access failed; latency, absolute error counts, traffic, resource pressure and event-loop lag were not independently verified. | ✗ |
| Kubernetes | Access failed; pod health, deployed revision and deployment timing remain unknown. | ✗ |
| Application logs and traces | No production log or trace query completed. No dependency failure or request-level causal mechanism was established. | ✗ |

### Discrepancies
- Multiple Slack alerts are one evidence source, not independent corroboration. No root cause meets the two-source requirement; agrees=false denotes unavailable corroboration, not contradictory evidence.
- Cloud Monitoring queried CRM-conversations instead of conversations-reporting-api. Zero returned series cannot establish healthy operation.
- Empty arrays and false fields for errors, deployments and cross-service impact represent missing checks, not confirmed absence.
- The supplied legacy GCP Log Explorer URL is unverified; production logs are reported to reside in ClickHouse.
- The reported pipeline completion and promotion preceded the alert by approximately 4h26m and 4h13m. Deployment causation is unproven.
- Falsification remains pending: verify deployed dependency usage and correlate request-linked dependency waits with route error counts and latency. Historical reporting-worker OpenSearch incidents concern a different workload and cannot validate this API incident.

## Deep Dive Findings

{
  "status": "blocked_live_verification",
  "workload": "conversations-reporting-api",
  "cluster": "servers-usc1-prd-cluster",
  "window": {
    "utc": "2026-12-10T17:07:00Z/2026-12-10T17:43:00Z",
    "ist": "2026-12-10 22:37–23:13"
  },
  "root_cause": null,
  "confidence": "Low",
  "findings": [
    {
      "finding": "Grafana access remains blocked on this pass.",
      "evidence": "Existing CLI session validation against /api/org failed with 'login refresh failed: read ECONNRESET'.",
      "implication": "Neither an expired session nor a production outage is established by this connection failure."
    },
    {
      "finding": "The existing Grafana CLI supports production ClickHouse log and trace queries, but authentication validation failed before any query executed.",
      "tables": [
        "prod_logs.fluentLogsAllClusters",
        "prod_logs.otel_traces"
      ],
      "access_path": "Existing Grafana CLI; no native browser or Grafana connector available in this executor."
    },
    {
      "finding": "SQLite contains human-confirmed November reporting-worker incidents involving OpenSearch write saturation.",
      "investigation_ids": [
        "inv-2026-11-19-be311a9e",
        "inv-2026-11-18-195daa5d"
      ],
      "limitation": "Different workload and incident window; these records do not establish Elasticsearch latency as the cause of the current aggregate API alerts."
    }
  ],
  "measurements": {
    "route_error_and_request_counts": null,
    "latency_distributions": null,
    "affected_request_parameters": null,
    "request_linked_dependency_traces": null,
    "firestore_errors_and_rpc_waits": null,
    "per_pod_cpu": null,
    "event_loop_lag": null,
    "cross_service_impact": null,
    "deployed_revision": null,
    "recovery": null
  },
  "log_queries_used": [],
  "log_explorer_urls": [],
  "alert_source": "https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796924262504689",
  "limitations": "Reported 120s latency and 2.25% 5XX remain independently unverified. Firestore overload, Elasticsearch latency and IAM waits remain hypotheses. Unavailable evidence establishes neither healthy resources nor absent errors.",
  "next_action": "Restore access to https://grafana.platform.prd.msgsndr.net, then collect route counts and slow server spans with their dependency children for the specified window; correlate with pod metrics and deployed revision.",
  "approval_blocker": "Automatic approval review rejected the read-only outside-sandbox Grafana retry with 'approval request failed'."
}

## Evidence

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.type%3D%22k8s_container%22%0Aresource.labels.container_name%3D%22conversations-reporting-api%22%0Aseverity%3E%3DERROR%0A%22%2Fconversations-reporting%2Femails%2Faggregate%22;timeRange=2026-12-10T17%3A07%3A42Z%2F2026-12-10T17%3A42%3A42Z?project=highlevel-backend)

### Related incidents
- [Same endpoint also reported 2.25% 5XX — 10 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796924261407449)
- [Messages aggregate also reached 120s — 10 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796924262770879)
- [Production pipeline included reporting, succeeded at 18:41 IST — 10 Dec](https://gohighlevel.slack.com/archives/G01FL9T6UGL/p1796908308104029)
- [Team reported green routing issues, then default promotion — 9–10 Dec](https://gohighlevel.slack.com/archives/C096N87SBFW/p1796809130116989)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 692.2s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 4.0s | ✗ grafana: unknown |
| grafana-worker | worker | 42.0s | ✓ |
| kubectl-worker | worker | 71.1s | ✓ |
| log-explorer-worker | worker | 68.7s | ✓ |
| slack-worker | worker | 116.1s | ✓ |
| triage | worker | 25.8s | ✓ |
| triage_llm_ranking | decision | 56.1s | ✓ |
| deep_dive_pass_1 | worker | 58.4s | ✓ |
| follow_up_check | decision | 17.2s | ✓ |
| deep_dive_pass_2 | worker | 124.5s | ✓ |
| follow_up_check | decision | 18.1s | ✓ |
| deep_dive_pass_3 | worker | 64.1s | ✓ |
| cross_validation | worker | 26.1s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IX2VXULCRMJUS|#142948 HTTPLatencyPerRoute>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=6203186315525853107&alert_id=17154185353241207490|source>*) cluster: servers-usc1-prd-cluster summary: Application Latency Above Threshold threshold: 30s description: Latency for application - `conversations-reporting-api` route `/conversations-reporting/emails/aggregate` [GET] on servers-usc1-prd-cluster is above threshold for the last 5 minutes current_value: 120s dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/ghl-http-api-metrics/http-api-metrics?orgId=1&from=now-1h&to=now&var-datasource=ber8nnhvgsjy8f&var-cluster=servers-usc1-prd-cluster&var-sub_team=conversations&var-app=conversations-reporting-api&var-route=/conversations-reporting/emails/aggregate&var-method=GET|here> :package: Showing the last alert only out of 2 total. Visit <https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IX2VXULCRMJUS|the plugin page> to see them all. *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IX2VXULCRMJUS|#142948 HTTPLatencyPerRoute>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=6203186315525853107&amp;alert_id=17154185353241207490|source>*) cluster: servers-usc1-prd-cluster summary: Application Latency Above Threshold threshold: 30s description: Latency for application - `conversations-reporting-api` route `/conversations-reporting/emails/aggregate` [GET] on servers-usc1-prd-cluster is above threshold for the last 5 minutes current_value: 120s dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/ghl-http-api-metrics/http-api-metrics?orgId=1&amp;from=now-1h&amp;to=now&amp;var-datasource=ber8nnhvgsjy8f&amp;var-cluster=servers-usc1-prd-cluster&amp;var-sub_team=conversations&amp;var-app=conversations-reporting-api&amp;var-route=/conversations-reporting/emails/aggregate&amp;var-method=GET|here> :package: Showing the last alert only out of 2 total. Visit <https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IX2VXULCRMJUS|the plugin page> to see them all.
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-10T18:01:01.164Z*