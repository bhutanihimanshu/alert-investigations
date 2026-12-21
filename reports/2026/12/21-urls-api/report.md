# Alert Investigation: 5XXPercentagePerAPI

**Investigation ID**: inv-2026-12-21-3846b0cd
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-21T02:09:05.519Z
**Status**: delivering

## Root Cause

**Summary**: A workflow-start-associated traffic surge preceded elevated urls-api POST /urls/upsert 5XX responses. Metrics and traces support concurrent Firestore write-path degradation as the leading failure mechanism, but do not establish the complete surge-to-write-failure-to-5XX causal chain. The underlying trigger remains unresolved.
**Confidence**: medium
**Category**: suspected_dependency_write_degradation

## Triage

**Primary Anomaly**: traffic_spike
**Details**: urls-api POST /urls/upsert traffic rose from approximately 405 to 7,503 requests/s at 06:45–06:50 IST, preceding 5XX onset around 07:15 IST and approximately 203 errors/s at 07:40 IST. Partial Grafana results make magnitudes provisional. Fleet resource totals do not establish saturation. Firestore anomalies and IAM originId lookup warnings are correlated leads, not confirmed causes. No historical candidate matches this workload and failure signature.
**Anomalous**: Yes
**Deep Dive Direction**: YES — triage direction remains correct: widespread Firestore write deadlines explain failures; the traffic surge preceded write degradation, but its underlying trigger is unconfirmed.

Need baseline-versus-surge caller attribution via parent-span joins, retry counts, database-specific Firestore write latency/error metrics, per-pod utilization/event-loop lag/HPA behavior, and deployed revision/configuration changes. Contention, retry amplification, and IAM causation remain unproven.

## Cross-Validation

**Confidence**: medium

| Source | Finding | Agrees |
|--------|---------|--------|
| Grafana request metrics | Traffic increased sharply around 06:45–06:50 IST, preceding observed 5XX onset around 07:15 IST. Partial responses make magnitudes provisional; fleet resource totals do not prove saturation. | ✓ |
| Caller metrics and parent-span joins | Both identify automation-workflows-start-worker as a surge contributor. Partial metrics and 7,438 unmatched parent spans prevent reliable population attribution. | ✓ |
| Firestore client traces | At 07:35 IST, the sampled default-database Set operations had 96 errors and approximately 60-second p99; Get operations had no errors and 0.168-second p99. This confirms write-path degradation but does not directly link those errors to route 5XX responses. | ✓ |
| Slack and application logs | Firestore anomaly notifications and slow-query warnings support concurrent dependency degradation. IAM warnings lack a demonstrated causal link; Slack contains no human-confirmed diagnosis. | ✓ |
| Kubernetes | Access failed; pod health, resource limits, HPA behavior and deployment timing remain unverified. | ✗ |

### Discrepancies
- The alert reports 1.1542% 5XX versus 2.28% in a different metrics window; these values are not directly comparable.
- Firestore anomalies reportedly began around 06:45 IST, near surge onset; this does not establish that traffic caused database degradation.
- No ERROR application logs were found despite trace errors and HTTP 5XX; logging coverage or severity differences remain unresolved.
- Separate investigation passes querying the same telemetry are not independent corroboration. Slack anomaly notifications may also repeat underlying metrics.
- Falsification remains incomplete: correlate failed route spans with failed Firestore writes and compare successful requests. Server-side database metrics and per-pod/event-loop measurements are needed to distinguish backend delay from client queueing.
- Workflow trigger, retry amplification, contention, IAM causation and deployment involvement remain unproven. The supplied GCP log URL was not verified against the ClickHouse evidence.

## Deep Dive Findings

{
  "status": "partial",
  "workload": "urls-api",
  "route": "POST /urls/upsert",
  "date": "2026-12-21",
  "findings": [
    {
      "finding": "Workflow-start traffic is the leading identified contributor to the surge.",
      "confidence": "medium",
      "evidence": {
        "five_minute_request_rates": {
          "06:40_IST": {
            "automation-workflows-start-worker": 242.7,
            "conversations-bulk-internal-async-api": 75.65
          },
          "06:50_IST": {
            "automation-workflows-start-worker": 7316.65,
            "conversations-bulk-internal-async-api": 106.23
          }
        },
        "parent_span_join": "Two-second samples matched 6 workflow-start parent spans at 06:40 IST versus 1,382 at 06:50 IST. Bulk-internal matched 32 versus 33."
      },
      "limitations": "Both metrics responses report isPartial=true. Surge parent lookup left 7,438 of 8,877 server spans unmatched within the bounded parent window. Magnitudes and population shares remain provisional."
    },
    {
      "finding": "Affected Firestore writes target the (default) database.",
      "confidence": "high",
      "evidence": "At 07:35:00–07:35:02 IST, 8,784 DocumentReference.Set spans included 96 errors and approximately 60-second p99. In the same sample, 6,213 DocumentReference.Get spans had zero errors and 0.168-second p99.",
      "limitations": "Client-side timings do not distinguish Firestore backend delay from client queueing. Nested Batch.Commit spans duplicate the write operations and were not added."
    },
    {
      "finding": "Repeated requests within traces do not establish retries.",
      "confidence": "high",
      "evidence": "The 06:50 IST two-second sample contains 8,877 route spans across 2,415 distinct traces; all have nonempty parent IDs.",
      "interpretation": "Multiple calls may represent legitimate workflow fan-out or retries. Attempt identifiers and operation identity are required to distinguish them."
    }
  ],
  "root_cause": {
    "immediate_failure": "Previously observed Firestore write deadlines; this pass independently confirms write errors and approximately 60-second write latency.",
    "surge_source": "automation-workflows-start-worker, supported by caller-labelled metrics and parent-span joins.",
    "underlying_workflow_trigger": null,
    "contention_confirmed": false,
    "retry_amplification_confirmed": false,
    "iam_causation_confirmed": false
  },
  "log_queries_used": [
    "SELECT p.ServiceName,p.SpanName,count() n FROM (SELECT TraceId,ParentSpanId FROM prod_logs.otel_traces WHERE Timestamp>='2026-12-21 01:20:00' AND Timestamp<'2026-12-21 01:20:02' AND ServiceName='urls-api' AND SpanName='POST /urls/upsert') c LEFT JOIN (SELECT TraceId,SpanId,ServiceName,SpanName FROM prod_logs.otel_traces WHERE Timestamp>='2026-12-21 01:19:00' AND Timestamp<'2026-12-21 01:21:00') p ON c.TraceId=p.TraceId AND c.ParentSpanId=p.SpanId GROUP BY p.ServiceName,p.SpanName ORDER BY n DESC LIMIT 15",
    "SELECT p.ServiceName,p.SpanName,count() n FROM (SELECT TraceId,ParentSpanId FROM prod_logs.otel_traces WHERE Timestamp>='2026-12-21 01:10:00' AND Timestamp<'2026-12-21 01:10:02' AND ServiceName='urls-api' AND SpanName='POST /urls/upsert') c LEFT JOIN (SELECT TraceId,SpanId,ServiceName,SpanName FROM prod_logs.otel_traces WHERE Timestamp>='2026-12-21 01:09:00' AND Timestamp<'2026-12-21 01:11:00') p ON c.TraceId=p.TraceId AND c.ParentSpanId=p.SpanId GROUP BY p.ServiceName,p.SpanName ORDER BY n DESC LIMIT 15",
    "SELECT SpanAttributes['gcp.firestore.settings.database_id'] db,SpanName,count() n,countIf(StatusCode='Error') errors,quantile(0.99)(Duration)/1e9 p99 FROM prod_logs.otel_traces WHERE Timestamp>='2026-12-21 02:05:00' AND Timestamp<'2026-12-21 02:05:02' AND ServiceName='urls-api' AND ScopeName='@google-cloud/firestore' GROUP BY ALL ORDER BY n DESC LIMIT 12",
    "SELECT count() spans,uniqExact(TraceId) traces,countIf(ParentSpanId='') empty_parent FROM prod_logs.otel_traces WHERE Timestamp>='2026-12-21 01:20:00' AND Timestamp<'2026-12-21 01:20:02' AND ServiceName='urls-api' AND SpanName='POST /urls/upsert'"
  ],
  "metrics_query": "sum by (sourceContainer,channel,source)(rate(http_requests_total{container=\"urls-api\",route=\"/urls/upsert\",cluster=\"servers-usc1-prd-cluster\"}[5m]))",
  "log_explorer_urls": [],
  "query_interface": "https://grafana.platform.prd.msgsndr.net/explore",
  "access": "Existing Grafana session CLI; /api/org validation succeeded.",
  "limitations": [
    "Database server-side metrics, per-pod utilization, event-loop lag, HPA behavior and deployed revisions remain unverified.",
    "Parallel delegation failed to initialize.",
    "No production changes, messages or additional orchestrator investigations were performed."
  ],
  "recommended_next_action": "Inspect workflow-start message volume, delivery attempts and workflow/location distribution around 06:45 IST to distinguish genuine workflow activity from retry amplification; correlate with database server-side write metrics before selecting mitigation."
}

## Evidence

### Dashboards (incident window)
- [Request rate — urls-api POST /urls/upsert, sharp increase before errors](https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f?orgId=1&from=1797815100000&to=1797819000000&var-datasource=ber8nnhvgsjy8f&var-cluster=servers-usc1-prd-cluster&var-container=urls-api&var-method=POST&var-route=%2Furls%2Fupsert&var-pod_name=All&viewPanel=1)

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.labels.container_name%3D%22urls-api%22%0Aseverity%3DWARNING%0A%22originId%20lookup%20failed%22;timeRange=2026-12-21T01%3A56%3A00Z%2F2026-12-21T02%3A06%3A00Z?project=highlevel-backend)

### Related incidents
- [Firestore urls-api errors and Commit/RunQuery latency anomalies — 21 Dec](https://gohighlevel.slack.com/archives/C09JSAXKKG8/p1797818044592379?thread_ts=1797816606.929809)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 724.3s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 3.3s | ✓ |
| grafana-worker | worker | 91.5s | ✓ |
| kubectl-worker | worker | 60.8s | ✓ |
| log-explorer-worker | worker | 87.3s | ✓ |
| slack-worker | worker | 61.7s | ✓ |
| triage | worker | 13.9s | ✓ |
| triage_llm_ranking | decision | 33.5s | ✓ |
| deep_dive_pass_1 | worker | 109.3s | ✓ |
| follow_up_check | decision | 8.7s | ✓ |
| deep_dive_pass_2 | worker | 115.7s | ✓ |
| follow_up_check | decision | 10.7s | ✓ |
| deep_dive_pass_3 | worker | 106.3s | ✓ |
| cross_validation | worker | 21.7s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IYLKKNW7JJG3R|#144067 5XXPercentagePerAPI>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=10727950922855835787&amp;alert_id=14035981095510813654|source>*) app: urls-api route: /urls/upsert method: POST summary: 5XX Error Rate Above Threshold - Per API logs_link: <https://hyperdx.platform.prd.msgsndr.net/dashboards/6abc04ea06e1c8259f0f477e?view=developer&amp;source=6aa77741acd7321c4deda7ba&amp;where=container_name%253A%2522urls-api%2522%2520AND%2520http_status%253A%255B500%2520TO%2520%252A%255D&amp;select=timestamp%252C%2520deployment_name%252C%2520log_level%252Clog&amp;whereLanguage=lucene&amp;filters=%255B%255D&amp;orderBy=timestamp%2520DESC&amp;from=&amp;to=&amp;isLive=true&amp;liveInterval=1800000&amp;refreshFrequency=10000&amp;mode=results&amp;denoise=false&amp;granularity=auto|here> threshold: 1% current_value: 1.15421227986673 dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&amp;from=now-15m&amp;to=now&amp;viewPanel=14&amp;var-container=urls-api|here> *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IYLKKNW7JJG3R|#144067 5XXPercentagePerAPI>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=10727950922855835787&amp;alert_id=14035981095510813654|source>*) app: urls-api route: /urls/upsert method: POST summary: 5XX Error Rate Above Threshold - Per API logs_link: <https://hyperdx.platform.prd.msgsndr.net/dashboards/6abc04ea06e1c8259f0f477e?view=developer&amp;source=6aa77741acd7321c4deda7ba&amp;where=container_name%253A%2522urls-api%2522%2520AND%2520http_status%253A%255B500%2520TO%2520%252A%255D&amp;select=timestamp%252C%2520deployment_name%252C%2520log_level%252Clog&amp;whereLanguage=lucene&amp;filters=%255B%255D&amp;orderBy=timestamp%2520DESC&amp;from=&amp;to=&amp;isLive=true&amp;liveInterval=1800000&amp;refreshFrequency=10000&amp;mode=results&amp;denoise=false&amp;granularity=auto|here> threshold: 1% current_value: 1.15421227986673 dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/d2db17da-530c-43f3-9273-c0fd664c591f/api-requests-overview?orgId=1&amp;from=now-15m&amp;to=now&amp;viewPanel=14&amp;var-container=urls-api|here>
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-21T02:21:45.659Z*