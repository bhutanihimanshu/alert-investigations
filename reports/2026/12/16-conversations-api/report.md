# Alert Investigation: 5XXPercentagePerAPI

**Investigation ID**: inv-2026-12-16-f3a76440
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-16T08:55:39.770Z
**Status**: delivering

## Root Cause

**Summary**: Firestore transaction contention with exhausted retries is a supported failure mechanism for a subset of TikTok contact-upsert HTTP 500s and accompanies every observed failing trace. The trigger behind the contention and its causal role across all failures remain unresolved; a complete root cause lacks two independent supporting sources.
**Confidence**: medium
**Category**: firestore_transaction_contention

## Triage

**Primary Anomaly**: error_spike
**Details**: TikTok contact-upsert reported 72.41% 5XX at 14:25:39 IST on 16 Dec. Partial Grafana telemetry supports a route-level anomaly: 1,171 of 1,177 observed seven-day errors occurred in the latest 24 hours. Incident-window absolute counts remain unknown. Concurrent OAuth timeouts, missing indexes and grammar errors are service-wide and not linked to this route. Resource saturation and recovery are unproven. None of the supplied historical candidates establishes a matching RCA; the earlier reporting/ES incident concerns a different service.
**Anomalous**: Yes
**Deep Dive Direction**: YES — the triage direction remains correct. Firestore contention is directly linked to one HTTP 500, but its role in the other 171 failures is unverified.

Need the deployed image’s source commit, complete failing traces and correlated application logs to identify the contended document, competing writers, and prevalence across failures before determining root cause.

## Cross-Validation

**Confidence**: medium

| Source | Finding | Agrees |
|--------|---------|--------|
| Distributed traces | All 172 observed HTTP 500 traces contained Firestore contention; 45 explicitly recorded exhausted transaction retries. Contention also appeared in 15 successful traces, so contention alone is insufficient to explain failure. | ✓ |
| Grafana metrics | Partial telemetry independently supports a route-level 5XX anomaly, but does not establish Firestore causation or reproduce the exact incident-window percentage. | ✓ |
| Application logs | Targeted searches found no route-specific contention records. Service-wide OAuth timeouts, missing indexes and grammar errors are not linked to these failures. | ✗ |
| Slack | Confirms the alert notification at 14:25:39 IST and a preceding reported deployment; provides no human diagnosis or evidence of deployment causation. | ✗ |
| Kubernetes | API access failed; pod health, resource pressure and rollout timing remain unverified. | ✗ |

### Discrepancies
- Metrics and traces corroborate failures, but the contention-to-retry-exhaustion mechanism has only one evidence source; multiple spans are not independent confirmation.
- The 172 failing traces are observed traces, not verified complete request totals. The reported 72.41% rate remains unreproduced.
- Successful requests with contention falsify the claim that any contention necessarily causes HTTP 500; explicit retry exhaustion is established for only 45 failures.
- The contended document, competing writers and deployed source commit are unknown. Increased concurrency, duplicate requests and deployment causation remain hypotheses.
- Recovery, resource saturation and cross-service infrastructure impact are unverified. The supplied GCP URL is unverified and does not substantiate the route-specific mechanism.

## Deep Dive Findings

{
  "status": "partial",
  "confidence": "medium",
  "summary": "Firestore contention is linked to all 172 previously observed failing traces, not just one. Retry exhaustion is explicitly recorded in 45 failing traces. The contended document, competing writers and deployed source commit remain unresolved.",
  "window_ist": ["2026-12-16T14:20:00+05:30", "2026-12-16T14:30:00+05:30"],
  "findings": {
    "contention_prevalence": {
      "http_500_traces_with_contention": 172,
      "http_201_traces_with_contention": 15,
      "http_500_traces_with_explicit_transaction_retry_exhaustion": 45,
      "interpretation": "Contention accompanies every observed failure, but also some successful requests. Contention alone does not guarantee failure.",
      "limitation": "Trace counts are not verified complete traffic totals. Missing retry-exhaustion spans do not establish that retries succeeded."
    },
    "expanded_trace": {
      "trace_id": "94749a3d84215780a3120f6685bdc545",
      "returned_spans": 50,
      "query_limit": 300,
      "http_status": 500,
      "transaction_status": "Error",
      "attempts_allowed": 5,
      "attempts_remaining": 0,
      "database": "highlevel-backend/(default)",
      "commit_doc_count": 1,
      "location_id": "vUtmhch8uW2wocxQ9ACV",
      "finding": "Transaction.Run exhausted retries with cross-transaction contention. Retrieved account lookup, OAuth authentication and location HTTP calls returned 200.",
      "limitation": "The query no longer hit its row limit, but telemetry completeness is unproven. doc_count=1 does not identify the document or establish a single shared document across requests."
    },
    "application_logs": {
      "matching_warning_error_records": 0,
      "interpretation": "The targeted raw-log search did not recover TikTok/contention application warnings or errors; this does not prove they were absent."
    },
    "deployed_source_commit": null
  },
  "causal_assessment": "Evidence supports Firestore transaction contention and exhausted retries as a failure mechanism. It does not yet explain why competing transactions increased or establish the deployed catch-and-rethrow implementation.",
  "queries_used": [
    "SELECT SpanAttributes['http.status_code'] status,uniqExact(TraceId) traces FROM prod_logs.otel_traces WHERE Timestamp >= '2026-12-16 08:50:00' AND Timestamp < '2026-12-16 09:00:00' AND ServiceName='conversations-api' AND SpanName='POST /conversations/providers/tiktok/contact-upsert' AND SpanKind='Server' AND TraceId IN (SELECT TraceId FROM prod_logs.otel_traces WHERE Timestamp >= '2026-12-16 08:49:00' AND Timestamp < '2026-12-16 09:01:00' AND StatusMessage LIKE '%cross-transaction contention%') GROUP BY status",
    "SELECT SpanAttributes['http.status_code'] status,uniqExact(TraceId) traces FROM prod_logs.otel_traces WHERE Timestamp >= '2026-12-16 08:50:00' AND Timestamp < '2026-12-16 09:00:00' AND ServiceName='conversations-api' AND SpanName='POST /conversations/providers/tiktok/contact-upsert' AND TraceId IN (SELECT TraceId FROM prod_logs.otel_traces WHERE Timestamp >= '2026-12-16 08:49:00' AND Timestamp < '2026-12-16 09:01:00' AND SpanName='Transaction.Run' AND SpanAttributes['attempts_remaining']='0' AND StatusMessage LIKE '%cross-transaction contention%') GROUP BY status",
    "SELECT SpanName,StatusCode,StatusMessage,SpanAttributes FROM prod_logs.otel_traces WHERE Timestamp >= '2026-12-16 08:49:00' AND Timestamp < '2026-12-16 09:01:00' AND TraceId='94749a3d84215780a3120f6685bdc545' ORDER BY Timestamp LIMIT 300",
    "SELECT timestamp,log_level,log,json_payload FROM prod_logs.fluentLogsAllClusters WHERE timestamp >= '2026-12-16 08:50:00' AND timestamp < '2026-12-16 09:00:00' AND deployment_name='conversations-api' AND log_level IN ('warn','error','WARN','ERROR') AND (log ILIKE '%contention%' OR log ILIKE '%tiktok%' OR log ILIKE '%contact upsert%') LIMIT 5"
  ],
  "log_explorer_urls": [],
  "limitations": [
    "Image-to-commit investigation delegation failed to load child context; source mapping remains unfinished.",
    "No document path or competing-writer identity was established.",
    "No independent application-log confirmation, deployment causation or recovery verification."
  ],
  "next_action": "Retrieve image build provenance and document-level transaction context for the affected location. Identify competing writes before choosing serialization, deduplication or retry changes.",
  "access": "Existing Grafana skill CLI and saved browser session; /api/org succeeded. Read-only ClickHouse queries."
}

## Evidence

### Dashboards (incident window)
- [5XX percentage — conversations-api TikTok contact-upsert, preceding 24-hour spike](https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f?orgId=1&from=1797352608000&to=1797439008000&var-datasource=ber8nnhvgsjy8f&var-cluster=servers-usc1-prd-cluster&var-container=conversations-api&var-method=POST&var-route=%2Fconversations%2Fproviders%2Ftiktok%2Fcontact-upsert&var-pod_name=All&viewPanel=14)

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.labels.container_name%3D%22conversations-api%22%0Aseverity%3E%3DERROR%0AtextPayload%3A%22OauthRateLimiterError%22;timeRange=2026-12-16T08%3A50%3A00Z%2F2026-12-16T09%3A00%3A00Z?project=highlevel-backend)

### Related incidents
- [Conversations production deployment and successful RCS sanity before alert — 16 Dec](https://gohighlevel.slack.com/archives/C013CG4N7U0/p1797399590380919)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 845.7s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 2.8s | ✓ |
| grafana-worker | worker | 139.8s | ✓ |
| kubectl-worker | worker | 56.0s | ✓ |
| log-explorer-worker | worker | 103.2s | ✓ |
| slack-worker | worker | 59.7s | ✓ |
| triage | worker | 16.6s | ✓ |
| triage_llm_ranking | decision | 38.3s | ✓ |
| deep_dive_pass_1 | worker | 129.1s | ✓ |
| follow_up_check | decision | 9.6s | ✓ |
| deep_dive_pass_2 | worker | 139.2s | ✓ |
| follow_up_check | decision | 10.8s | ✓ |
| deep_dive_pass_3 | worker | 119.1s | ✓ |
| cross_validation | worker | 21.7s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/II41DWH2JBTJ5|#143633 5XXPercentagePerAPI>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=10727950922855835787&alert_id=794047579287007069|source>*) app: conversations-api route: /conversations/providers/tiktok/contact-upsert method: POST summary: 5XX Error Rate Above Threshold - Per API logs_link: <https://hyperdx.platform.prd.msgsndr.net/dashboards/6abc04ea06e1c8259f0f477e?view=developer&source=6aa77741acd7321c4deda7ba&where=container_name%253A%2522conversations-api%2522%2520AND%2520http_status%253A%255B500%2520TO%2520%252A%255D&select=timestamp%252C%2520deployment_name%252C%2520log_level%252Clog&whereLanguage=lucene&filters=%255B%255D&orderBy=timestamp%2520DESC&from=&to=&isLive=true&liveInterval=1800000&refreshFrequency=10000&mode=results&denoise=false&granularity=auto|here> threshold: 1% current_value: 72.41379310344828 dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&from=now-15m&to=now&viewPanel=14&var-container=conversations-api|here> :package: Showing the last alert only out of 4 total. Visit <https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/II41DWH2JBTJ5|the plugin page> to see them all. *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/II41DWH2JBTJ5|#143633 5XXPercentagePerAPI>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=10727950922855835787&amp;alert_id=794047579287007069|source>*) app: conversations-api route: /conversations/providers/tiktok/contact-upsert method: POST summary: 5XX Error Rate Above Threshold - Per API logs_link: <https://hyperdx.platform.prd.msgsndr.net/dashboards/6abc04ea06e1c8259f0f477e?view=developer&amp;source=6aa77741acd7321c4deda7ba&amp;where=container_name%253A%2522conversations-api%2522%2520AND%2520http_status%253A%255B500%2520TO%2520%252A%255D&amp;select=timestamp%252C%2520deployment_name%252C%2520log_level%252Clog&amp;whereLanguage=lucene&amp;filters=%255B%255D&amp;orderBy=timestamp%2520DESC&amp;from=&amp;to=&amp;isLive=true&amp;liveInterval=1800000&amp;refreshFrequency=10000&amp;mode=results&amp;denoise=false&amp;granularity=auto|here> threshold: 1% current_value: 72.41379310344828 dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&amp;from=now-15m&amp;to=now&amp;viewPanel=14&amp;var-container=conversations-api|here> :package: Showing the last alert only out of 4 total. Visit <https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/II41DWH2JBTJ5|the plugin page> to see them all.
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-16T16:46:37.429Z*