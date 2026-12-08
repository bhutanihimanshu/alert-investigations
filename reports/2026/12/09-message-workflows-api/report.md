# Alert Investigation: Unknown

**Investigation ID**: inv-2026-12-08-5e58f362
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: servers-usc1-prd-cluster
**Channel**: slack
**Detected**: 2026-12-08T23:03:01.432Z
**Status**: delivering

## Root Cause

**Summary**: Firestore RPC waiting and failures directly contributed to latency in both send APIs during the onset window, corroborated by request-linked traces, application logs and contemporaneous latency metrics. Multiple downstream waiting paths were present. The initiating fault and each dependency's share of overall latency and 5xx impact remain unproven.
**Confidence**: medium
**Category**: downstream_dependency_latency_initiator_unconfirmed

## Triage

**Primary Anomaly**: error_spike
**Details**: POST /conversations/messages p99 reached 100.6s and 5xx reached 0.5191% at 04:24 IST on December 9. Latency rose before traffic peaked at 04:36; sampled CPU and memory were within historical ranges. Metrics recovered by 04:50. Another send API alerted on a different cluster, suggesting possible shared dependency impact. The ERROR histogram peaked at 2,853/min at 04:35, but spans clusters and does not establish the cause of the earlier latency peak.
**Anomalous**: Yes
**Deep Dive Direction**: YES — The triage direction remains correct: shared Firestore degradation is the leading explanation, but the initiating cause is unproven.

Need both APIs’ slow-request traces and production ERROR/WARN logs for 04:16–04:24 IST, including later completions; Contacts API timings; Firestore RPC durations, statuses, retry attempts and backoff; and deployment/configuration audit events to distinguish backend, network and SDK causes.

## Cross-Validation

**Confidence**: medium

| Source | Finding | Agrees |
|--------|---------|--------|
| Grafana metrics | Route p99 and 5xx peaked together at 04:24 IST. Latency preceded peak traffic; sampled CPU and memory were within historical ranges. Supports downstream waiting but does not identify the dependency. | ✓ |
| Request-linked traces | Both APIs have direct Firestore reads lasting 182–203s with UNAVAILABLE RPC failures. One read consumed 182.41s of a 185.53s request, establishing a direct latency mechanism. | ✓ |
| Production application logs | A workflow slow-query log corroborates the 203.164s Firestore read; deadline exceptions occur in send paths. Logs independently support Firestore contribution, although the matching slow-query log describes the same operation as its trace. | ✓ |
| Slack context | Another send API alerted on a different cluster 95 seconds later. Supports concurrent impact, but no human RCA establishes a shared initiating cause. | ✓ |

### Discrepancies
- Firestore contribution is strongly supported; backend degradation versus network, transport or SDK initiation remains unresolved.
- Falsification check: another slow workflow request had millisecond Firestore reads and waited on email-isv. Firestore cannot explain every slow request; Contacts API waiting is also observed.
- The aggregate ERROR peak occurred at 04:35 IST, 11 minutes after peak latency, spans clusters and mixes failure paths. It cannot establish the initiating cause.
- The workflow Firestore child outlived its HTTP parent. Recorded successful HTTP statuses and failed RPC counts do not establish unique failed HTTP requests or explain the entire 5xx spike.
- Kubernetes verification was blocked; deployment/configuration audits and event-loop evidence are unavailable. Coarse resource samples cannot exclude brief saturation, and dashboard p99 aggregation was not matched to the alert rule.

## Deep Dive Findings

{
  "summary": "Production logs and request-linked traces confirm Firestore waiting contributed directly to both APIs’ latency. Retries occurred, but backend versus network initiation remains unresolved.",
  "confidence": {
    "firestore_contribution": "high",
    "initiating_cause": "low"
  },
  "window": {
    "date": "2026-12-09",
    "request_starts_ist": "04:16–04:24",
    "logs_and_later_completions_ist": "04:16–04:30"
  },
  "findings": [
    {
      "finding": "A send request spent 182.41 seconds in a direct Firestore read.",
      "workload": "conversations-messages-send-api",
      "trace_id": "3c2a1c8d79c454172ab242de41bf8625",
      "request_span_id": "349eae824e09761e",
      "start_ist": "04:18:42.635",
      "request_duration_seconds": 185.528,
      "http_status": 201,
      "evidence": "Its child DocumentReference.Get lasted 182.410s. The first BatchGetDocuments gRPC span lasted 181.863s and returned 14 UNAVAILABLE: datastore operation timed out or temporarily unavailable. A second call succeeded in 0.010s.",
      "retry_assessment": "Approximately 0.54s separated the two gRPC calls. This interval includes possible backoff and scheduling; it is not a measured backoff timer. Most observed delay was inside the first gRPC span, whose internal transport attempts remain unobserved."
    },
    {
      "finding": "The workflow API also has parent-linked Firestore waiting.",
      "workload": "conversations-send-message-workflows-api",
      "trace_id": "8b5ba0d523c98de6b76f243f12f1af0c",
      "request_span_id": "af7469b8b3004e5b",
      "start_ist": "04:17:51.626",
      "evidence": "The HTTP span lasted 180.076s. Its direct DocumentReference.Get child lasted 203.164s, including a BatchGetDocuments gRPC span returning UNAVAILABLE after 143.369s. A production slow-query log independently recorded a locations read lasting 203.164s.",
      "qualification": "The child outlived the HTTP span; the recorded HTTP 200 does not establish that all downstream work completed before the response."
    },
    {
      "finding": "Both workloads recorded Firestore RPC failures during the onset window.",
      "window_basis": "Spans starting 04:16–04:24 IST, including later completions.",
      "rpc_span_counts": {
        "conversations-send-message-workflows-api": {
          "UNAVAILABLE": 611,
          "DEADLINE_EXCEEDED": 258
        },
        "conversations-messages-send-api": {
          "UNAVAILABLE": 245,
          "DEADLINE_EXCEEDED": 130
        }
      },
      "qualification": "These are recorded RPC spans, not unique failed HTTP requests. Production ERROR logs also contain Firestore deadline exceptions in SMS/WhatsApp/RCS and email send paths."
    },
    {
      "finding": "Contacts API waiting is an additional observed latency path.",
      "evidence": "Outbound GET spans to contacts-get-internal-api-service had approximate p99 durations of 17.78s for workflow send and 18.88s for message send; maxima were 238.46s and 193.10s respectively.",
      "qualification": "These are workload-level client-span aggregates. Contacts server-side causation was not traced, and these durations must not be added to the sampled requests above."
    },
    {
      "finding": "The aggregate ERROR count mixes several failure paths.",
      "evidence": "During 04:16–04:30 IST, workflow send logged 8,010 conversations-ai-api ECONNABORTED entries and 8,010 paired handleManualMessage errors. Another sampled workflow request waited on email-isv while its direct Firestore reads were milliseconds.",
      "implication": "Neither the ERROR histogram nor direct Firestore reads alone explain every slow request. The evidence supports multiple downstream waiting paths."
    }
  ],
  "access": {
    "successful_path": "Existing Grafana CLI session, then read-only SQL through Grafana datasource afure1n2cc3cwd: ClickHouse Prod Logs.",
    "tables": [
      "prod_logs.fluentLogsServersNewCluster",
      "prod_logs.fluentLogsWebUsersServersCluster",
      "prod_logs.otel_traces"
    ],
    "other_results": "Tempo returned project-not-found/access-denied. Delegation failed to load executor context; checks continued directly."
  },
  "remaining_unknowns": [
    "Firestore backend processing versus network/transport waiting inside the long gRPC spans.",
    "Internal transport retry attempts and exact backoff beyond the two observed calls.",
    "Deployment/configuration audit events were not retrieved; absence of changes is not established."
  ],
  "log_queries_used": [
    "SELECT substring(log,1,240) AS message,count() AS n FROM prod_logs.fluentLogsServersNewCluster WHERE timestamp >= '2026-12-08 22:46:00' AND timestamp < '2026-12-08 23:00:00' AND deployment_name='conversations-send-message-workflows-api' AND log_level='error' GROUP BY message ORDER BY n DESC LIMIT 15",
    "SELECT substring(log,1,240) AS message,count() AS n FROM prod_logs.fluentLogsWebUsersServersCluster WHERE timestamp >= '2026-12-08 22:46:00' AND timestamp < '2026-12-08 23:00:00' AND deployment_name='conversations-messages-send-api' AND log_level IN ('error','warn') GROUP BY message ORDER BY n DESC LIMIT 15",
    "SELECT Timestamp,SpanId,ParentSpanId,SpanName,Duration/1e9 AS seconds,StatusCode,substring(StatusMessage,1,200) AS status_message,`Events.Timestamp` AS event_times,`Events.Name` AS events,`Events.Attributes` AS event_attrs FROM prod_logs.otel_traces WHERE Timestamp >= '2026-12-08 22:48:42' AND Timestamp < '2026-12-08 22:51:46' AND TraceId='3c2a1c8d79c454172ab242de41bf8625' AND (SpanId='209f5eeb076fd332' OR ParentSpanId='209f5eeb076fd332') ORDER BY Timestamp LIMIT 10"
  ],
  "log_explorer_urls": [],
  "source_urls": [
    "https://grafana.platform.prd.msgsndr.net/explore",
    "https://grafana.platform.prd.msgsndr.net/d/ghl-http-api-metrics?orgId=1&from=1796769000000&to=1796772600000&var-datasource=ber8nnhvgsjy8f&var-cluster=servers-usc1-prd-cluster&var-sub_team=conversations&var-app=conversations-send-message-workflows-api&var-route=%2Fconversations%2Fmessages&var-method=POST&viewPanel=7"
  ],
  "next_action": "Use the identified traces and RPC timestamps to obtain Firestore backend/network telemetry and deployment/configuration audits. Do not select a rollback or retry-policy change from correlation alone."
}

## Evidence

### Dashboards (incident window)
- [p99 latency — conversations-send-message-workflows-api: 100.6s peak, then recovery](https://grafana.platform.prd.msgsndr.net/d/ghl-http-api-metrics?orgId=1&from=1796769000000&to=1796772600000&var-datasource=ber8nnhvgsjy8f&var-cluster=servers-usc1-prd-cluster&var-sub_team=conversations&var-app=conversations-send-message-workflows-api&var-route=%2Fconversations%2Fmessages&var-method=POST&viewPanel=7)
- [5xx percentage — conversations-send-message-workflows-api: 0.519% peak at 04:24 IST](https://grafana.platform.prd.msgsndr.net/d/ghl-http-api-metrics?orgId=1&from=1796769000000&to=1796772600000&var-datasource=ber8nnhvgsjy8f&var-cluster=servers-usc1-prd-cluster&var-sub_team=conversations&var-app=conversations-send-message-workflows-api&var-route=%2Fconversations%2Fmessages&var-method=POST&viewPanel=5)
- [Request volume — conversations-send-message-workflows-api: surge followed latency onset](https://grafana.platform.prd.msgsndr.net/d/ghl-http-api-metrics?orgId=1&from=1796769000000&to=1796772600000&var-datasource=ber8nnhvgsjy8f&var-cluster=servers-usc1-prd-cluster&var-sub_team=conversations&var-app=conversations-send-message-workflows-api&var-route=%2Fconversations%2Fmessages&var-method=POST&viewPanel=2)

### Related incidents
- [Concurrent send API latency on another cluster — 9 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796771076322879)
- [Conversations API and Twilio token-rotation deployment — 8 Dec](https://gohighlevel.slack.com/archives/C013CG4N7U0/p1796726016952149)
- [FB/IG worker deployment with reported successful sanity — 8 Dec](https://gohighlevel.slack.com/archives/C0CL7RPDKUH/p1796725470260739)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 1183.2s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 2.5s | ✓ |
| grafana-worker | worker | 145.1s | ✓ |
| kubectl-worker | worker | 65.2s | ✓ |
| log-explorer-worker | worker | 58.3s | ✓ |
| slack-worker | worker | 74.9s | ✓ |
| triage | worker | 17.9s | ✓ |
| triage_llm_ranking | decision | 53.0s | ✓ |
| deep_dive_pass_1 | worker | 214.3s | ✓ |
| follow_up_check | decision | 12.9s | ✓ |
| deep_dive_pass_2 | worker | 130.4s | ✓ |
| follow_up_check | decision | 12.8s | ✓ |
| deep_dive_pass_3 | worker | 371.7s | ✓ |
| cross_validation | worker | 24.0s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IQ1VDN92T5RV5|#142672 HTTPLatencyPerRoute>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=6203186315525853107&amp;alert_id=2785350053662132206|source>*) cluster: servers-usc1-prd-cluster summary: Application Latency Above Threshold threshold: 30s description: Latency for application - `conversations-send-message-workflows-api` route `/conversations/messages` [POST] on servers-usc1-prd-cluster is above threshold for the last 5 minutes current_value: 38.7653907496s dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/ghl-http-api-metrics/http-api-metrics?orgId=1&amp;from=now-1h&amp;to=now&amp;var-datasource=ber8nnhvgsjy8f&amp;var-cluster=servers-usc1-prd-cluster&amp;var-sub_team=conversations&amp;var-app=conversations-send-message-workflows-api&amp;var-route=/conversations/messages&amp;var-method=POST|here> *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IQ1VDN92T5RV5|#142672 HTTPLatencyPerRoute>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=6203186315525853107&amp;alert_id=2785350053662132206|source>*) cluster: servers-usc1-prd-cluster summary: Application Latency Above Threshold threshold: 30s description: Latency for application - `conversations-send-message-workflows-api` route `/conversations/messages` [POST] on servers-usc1-prd-cluster is above threshold for the last 5 minutes current_value: 38.7653907496s dashboard_link: <https://grafana.platform.prd.msgsndr.net/d/ghl-http-api-metrics/http-api-metrics?orgId=1&amp;from=now-1h&amp;to=now&amp;var-datasource=ber8nnhvgsjy8f&amp;var-cluster=servers-usc1-prd-cluster&amp;var-sub_team=conversations&amp;var-app=conversations-send-message-workflows-api&amp;var-route=/conversations/messages&amp;var-method=POST|here>
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-08T23:48:28.454Z*