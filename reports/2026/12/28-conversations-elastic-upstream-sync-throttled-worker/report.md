# Alert Investigation: Unknown

**Investigation ID**: inv-2026-12-28-47b99651
**Workload**: conversations-elastic-upstream-sync-throttled-worker
**Container**: conversations-elastic-upstream-sync-throttled-worker
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-28T05:55:48.248Z
**Status**: delivering

## Root Cause

**Summary**: Metrics and Slack independently corroborate a substantial, subsequently drained overflow backlog on December 27. Incoming work temporarily exceeded effective processing capacity. The specific trigger and limiting resource remain unresolved: CPU throttling, heavier Elasticsearch work and import-driven demand are not independently established as causes. Recover runtime configuration, incident-time arrival/ack/nack rates, Elasticsearch latency and tenant attribution before selecting CPU, replica or concurrency changes.
**Confidence**: medium
**Category**: overflow_processing_capacity_shortfall_unresolved_bottleneck

## Triage

**Primary Anomaly**: cpu_high
**Details**: Recurrent CPU quota pressure: throttled periods reached 100% historically against a 0.55-core limit. Current throttling is 18.31%, below baseline; no acute anomaly is established. Slack reports overflow backlogs and search-update delays, but queue metrics were not independently checked. Candidate inv-2026-12-27-c0a43c43 matches the workload and overflow-capacity pattern, not a confirmed causal chain. OOM and error spikes are unproven.
**Anomalous**: Yes
**Deep Dive Direction**: YES — The overflow-capacity direction remains correct, but CPU throttling is not established as the primary cause. Evidence points toward more Elasticsearch work per event and longer processing times.

More data needed: deployed concurrency and image revision, database-side latency versus client timings, tenant/import attribution, and a controlled CPU-capacity experiment holding replicas, concurrency, and event mix constant.

## Cross-Validation

**Confidence**: medium

| Source | Finding | Agrees |
|--------|---------|--------|
| Pub/Sub metrics | December 27 backlog peaked at 3,582,270 messages at 21:15 IST; oldest-message age reached 6,014 seconds at 22:50 IST. By 23:15 IST, sampled backlog was 10 messages. Confirms temporary processing capacity insufficient for incoming work. | ✓ |
| Slack threads | Reports of approximately 3.5M queued messages during December 27 align with independent queue metrics. Import attribution and customer-specific search delays remain unverified. | ✓ |
| Resource and image metrics | Recurrent CPU throttling and a five-replica ceiling support capacity investigation, but do not establish CPU as the bottleneck. Matching images and five pods at comparison snapshots weaken a newly deployed image explanation; historical image queries were partial. | ✓ |
| Firestore metrics and worker traces | Worker client durations increased substantially more than database-wide request latency. This weakens a database-wide Firestore slowdown explanation but does not distinguish workload-specific queries, client overhead, network delays or CPU scheduling. | ✓ |
| Kubernetes and application logs | Target-cluster Kubernetes access failed. Log checks covered December 28 rather than the December 27 backlog, so they cannot corroborate or falsify the incident mechanism. | ✗ |

### Discrepancies
- Triage marks an acute CPU anomaly despite current throttling being below baseline; historical backlog and current resource state are different assessment windows.
- Increased Elasticsearch work per event is referenced from previous passes, but supporting measurements are absent here; it remains a hypothesis.
- Same-image snapshots do not prove unchanged configuration or concurrency throughout the incident. Effective concurrency and deployed commit remain unknown.
- No ERROR/WARNING rows in later windows cannot exclude incident-time failures; cross-container impact was not assessed despite a false-valued output field.
- Pod counts were approximately uniform, contradicting meaningful pod skew. Oldest-message age also cannot establish every customer's search-update delay.

## Deep Dive Findings

{
  "workload": "conversations-elastic-upstream-sync-throttled-worker",
  "pass": 3,
  "confidence": "medium",
  "summary": "Confirmed a substantial December 27 backlog under the same image used December 26. Database-wide Firestore latency increased modestly compared with worker-observed delays. Increased work per event remains supported; CPU throttling is not established as the primary bottleneck.",
  "new_findings": {
    "backlog": {
      "subscription": "conversations-elastic-upstream-throttled-events-sub",
      "peak_messages": 3582270,
      "peak_time_ist": "2026-12-27 21:15",
      "maximum_oldest_unacked_seconds": 6014,
      "maximum_age_time_ist": "2026-12-27 22:50",
      "recovery_sample": {
        "time_ist": "2026-12-27 23:15",
        "messages": 10,
        "oldest_unacked_seconds": 1
      },
      "qualification": "Five-minute metric samples independently corroborate the reported backlog. Oldest-message age does not measure every customer's search-update delay."
    },
    "runtime": {
      "image_digest": "sha256:f6c6357b3ed1a4feb729f9d89eca486a1692f8c8a39ac6c17bdae67c9f5ed143",
      "evidence": "Historical kube_pod_container_info showed five pods with this image at December 26 10:30 IST and December 27 20:30 IST. GCR independently confirmed the digest.",
      "commit_revision": null,
      "commit_limitation": "Registry returned only the mutable latest tag, without a commit mapping.",
      "configured_flow_control_in_source": 80,
      "effective_runtime_flow_control": null,
      "runtime_limitation": "Targeted deployment read failed with Kubernetes API connection resets and timeouts."
    },
    "firestore_latency": {
      "database": "(default)",
      "metric_method": "Median of five-minute samples of exported latency sum/count, converted to milliseconds. Exported values were non-monotonic; counter rate() was not used for these results.",
      "windows_ist": {
        "baseline": "2026-12-26 10:05–11:05",
        "incident": "2026-12-27 20:25–21:15"
      },
      "database_wide_successful_request_mean_latency_ms": {
        "BatchGetDocuments": {
          "baseline": 5.37,
          "incident": 5.77
        },
        "RunQuery": {
          "baseline": 9.88,
          "incident": 12.13
        }
      },
      "worker_client_trace_mean_latency_ms": {
        "DocumentReference.Get": {
          "baseline": 107.27,
          "incident": 168.18
        },
        "Query.Get": {
          "baseline": 94.59,
          "incident": 179.24
        }
      },
      "interpretation": "Database-wide means did not increase enough to explain the worker's much larger client-duration increase. This weakens a database-wide slowdown hypothesis.",
      "qualification": "Database-wide metrics and sampled worker traces cover different populations. They cannot exclude workload-specific slow queries, network/client overhead or scheduling delays."
    },
    "tenant_attribution": {
      "verified": false,
      "new_source_identified": "Source code records main-lane overflow with locationId, model and timestamp in crm-conversations-es-monitoring-by-location-YYYY-MM-DD.",
      "access_result": "Grafana's Elasticsearch datasource returned '400 Authentication to data source failed'.",
      "next_evidence_needed": "Aggregate December 27 monitoring records by location and minute, then correlate with import-job records. These monitoring records identify overflow tenants but do not independently prove imports."
    }
  },
  "causal_assessment": {
    "supported": "The capped overflow lane accumulated millions of messages. Previous-pass evidence of more Elasticsearch operations per event and longer handlers remains the strongest explanation for reduced processing capacity.",
    "disproof_checks": "Both comparison snapshots used the same image and five pods. Firestore database-wide latency changed far less than worker timings.",
    "unresolved": "Effective concurrency, exact deployed source revision, Elasticsearch server-side latency, tenant/import attribution and CPU's independent contribution.",
    "recommended_next_action": "Recover the deployed manifest and tenant-monitoring access before selecting concurrency or capacity changes.",
    "cpu_experiment": "Not performed: read-only authorization excludes production changes. A separately authorized experiment should hold image, replicas, concurrency and event mix constant while varying CPU quota."
  },
  "log_queries_used": [
    {
      "purpose": "Revalidate worker Firestore duration comparison",
      "sql": "SELECT toDate(Timestamp) day,SpanName,count() n,round(avg(Duration)/1e6,2) ms FROM prod_logs.otel_traces WHERE ((Timestamp>='2026-12-26 05:00:00' AND Timestamp<'2026-12-26 05:05:00') OR (Timestamp>='2026-12-27 15:00:00' AND Timestamp<'2026-12-27 15:05:00')) AND ServiceName='conversations-elastic-upstream-sync-throttled-worker' AND ScopeName='@google-cloud/firestore' GROUP BY day,SpanName LIMIT 10",
      "result": "Six aggregate rows; corroborated previous-pass durations."
    }
  ],
  "log_explorer_urls": [
    {
      "name": "Worker Firestore trace comparison",
      "url": "https://grafana.platform.prd.msgsndr.net/explore?orgId=1&left=%7B%22datasource%22%3A%22afure1n2cc3cwd%22%2C%22queries%22%3A%5B%7B%22refId%22%3A%22A%22%2C%22datasource%22%3A%7B%22type%22%3A%22grafana-clickhouse-datasource%22%2C%22uid%22%3A%22afure1n2cc3cwd%22%7D%2C%22rawSql%22%3A%22SELECT%20toDate(Timestamp)%20day%2CSpanName%2Ccount()%20n%2Cround(avg(Duration)%2F1e6%2C2)%20ms%20FROM%20prod_logs.otel_traces%20WHERE%20((Timestamp%3E%3D'2026-12-26%2005%3A00%3A00'%20AND%20Timestamp%3C'2026-12-26%2005%3A05%3A00')%20OR%20(Timestamp%3E%3D'2026-12-27%2015%3A00%3A00'%20AND%20Timestamp%3C'2026-12-27%2015%3A05%3A00'))%20AND%20ServiceName%3D'conversations-elastic-upstream-sync-throttled-worker'%20AND%20ScopeName%3D'%40google-cloud%2Ffirestore'%20GROUP%20BY%20day%2CSpanName%20LIMIT%2010%22%2C%22format%22%3A1%7D%5D%2C%22range%22%3A%7B%22from%22%3A%222026-12-26T05%3A00%3A00Z%22%2C%22to%22%3A%222026-12-27T15%3A05%3A00Z%22%7D%7D",
      "validation": "Constructed from the successful query; not visually tested."
    }
  ],
  "limitations": [
    "Historical instant image queries reported isPartial=true; backlog and latency range responses did not report partial results.",
    "Source inspection used origin/master d440957c3f4465fb39a54c4140fbdc023384ca0a, not a verified deployed commit.",
    "Parallel agent launch failed; targeted checks continued directly.",
    "No production changes, messages, new orchestrator investigation or capacity experiment were performed."
  ],
  "access_path": "Validated saved-session Grafana CLI for metrics and ClickHouse; authenticated gcloud for registry metadata; read-only local Git and SQLite."
}

## Evidence

### Dashboards (incident window)
- [CPU usage — conversations-elastic-upstream-sync-throttled-worker (per-container peaks)](https://grafana.platform.prd.msgsndr.net/d/fec4bbf1-077a-4202-9d8c-9a720f8705e3?orgId=1&var-datasource=ber8nnhvgsjy8f&var-team=crm&var-sub_team=conversations&var-cluster=gke-workers-usc1-prd&var-namespace=default&var-deployment=conversations-elastic-upstream-sync-throttled-worker&var-replicaset=$__all&var-pod=$__all&var-container=conversations-elastic-upstream-sync-throttled-worker&var-rate_interval=5m&from=1797833066000&to=1798437866000&viewPanel=21)
- [Memory versus request — conversations-elastic-upstream-sync-throttled-worker (limited headroom)](https://grafana.platform.prd.msgsndr.net/d/fec4bbf1-077a-4202-9d8c-9a720f8705e3?orgId=1&var-datasource=ber8nnhvgsjy8f&var-team=crm&var-sub_team=conversations&var-cluster=gke-workers-usc1-prd&var-namespace=default&var-deployment=conversations-elastic-upstream-sync-throttled-worker&var-replicaset=$__all&var-pod=$__all&var-container=conversations-elastic-upstream-sync-throttled-worker&from=1797833066000&to=1798437866000&viewPanel=26)
- [Replica count — conversations-elastic-upstream-sync-throttled-worker (historical scaling to five)](https://grafana.platform.prd.msgsndr.net/d/fec4bbf1-077a-4202-9d8c-9a720f8705e3?orgId=1&var-datasource=ber8nnhvgsjy8f&var-team=crm&var-sub_team=conversations&var-cluster=gke-workers-usc1-prd&var-namespace=default&var-deployment=conversations-elastic-upstream-sync-throttled-worker&from=1797833066000&to=1798437866000&viewPanel=53)
- [Messages by delivery attempt — conversations-elastic-upstream-sync-throttled-worker (traffic and redeliveries)](https://grafana.platform.prd.msgsndr.net/d/f8c0807d-8d1f-4619-a0fb-376d5579abb5?orgId=1&var-prom_datasource=ber8nnhvgsjy8f&var-subscription=conversations-elastic-upstream-throttled-events-sub&var-app=conversations-elastic-upstream-sync-throttled-worker&var-pod=.*&from=1797833066000&to=1798437866000&viewPanel=1)

### Related incidents
- [CPU requests reportedly doubled — 24 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1798129132402089)
- [Related production worker pipeline succeeded — 24 Dec](https://gohighlevel.slack.com/archives/G01FL9T6UGL/p1798131143637439)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 1730.5s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 138.8s | ✓ |
| grafana-worker | worker | 231.2s | ✓ |
| kubectl-worker | worker | 98.3s | ✓ |
| log-explorer-worker | worker | 136.9s | ✓ |
| slack-worker | worker | 121.7s | ✓ |
| triage | worker | 14.4s | ✓ |
| triage_llm_ranking | decision | 34.6s | ✓ |
| deep_dive_pass_1 | worker | 362.3s | ✓ |
| follow_up_check | decision | 12.9s | ✓ |
| deep_dive_pass_2 | worker | 280.6s | ✓ |
| follow_up_check | decision | 9.2s | ✓ |
| deep_dive_pass_3 | worker | 267.3s | ✓ |
| cross_validation | worker | 22.5s | ✓ |

## Alert Context

```
||<@U05GN1Z8PNC> Can you look into `conversations-elastic-upstream-sync-throttled-worker` getting these many alerts, check if we need to update infra resources here. Can you look into conversations-elastic-upstream-sync-throttled-worker getting these many alerts, check if we need to update infra resources here.
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-28T06:24:25.745Z*