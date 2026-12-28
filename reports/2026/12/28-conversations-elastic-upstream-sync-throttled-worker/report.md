# Alert Investigation: Unknown

**Investigation ID**: inv-2026-12-28-2962de26
**Workload**: conversations-elastic-upstream-sync-throttled-worker
**Container**: conversations-elastic-upstream-sync-throttled-worker
**Cluster**: gke-workers-usc1-prd
**Channel**: slack
**Detected**: 2026-12-28T06:06:18.944Z
**Status**: delivering

## Root Cause

**Summary**: The warning condition is strongly supported: sustained resident memory exceeded 85% of the request. Post-burst retention is plausible, but no two independent sources establish the burst-to-retention causal chain or distinguish allocator retention from native leakage. Obtain allocation profiles and verify deployed configuration before changing concurrency or thresholds.
**Confidence**: low
**Category**: sustained_memory_usage_allocation_cause_unconfirmed

## Triage

**Primary Anomaly**: memory_high
**Details**: One older pod sustained approximately 886–906 MiB for three hours: about 88% of its 1024 MiB request and 80% of its 1126 MiB limit. Memory exceeded the reported warning threshold but remained below historical p95, without sharp growth or a concurrent CPU/throughput spike. Partial metrics and unavailable kubectl evidence prevent ruling out termination events. No historical RCA is a confirmed match.
**Anomalous**: Yes
**Deep Dive Direction**: YES — The triage direction remains correct: post-burst resident-memory retention. Heap contraction while RSS stayed elevated supports this, but allocator retention versus native-memory leakage remains unresolved.

More data needed:
- Native-allocation profiles and process memory mappings before, during and after the same burst.
- Verified deployed image/configuration, flow-control values and measured active-handler counts.
- Complete incident-time memory, request and pod-label series across the alert’s five-minute window to reproduce the trigger.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Historical cAdvisor metrics and alert-rule replay | Working-set memory was 87.15–87.98% of the 1024 MiB request during 11:31–11:36 IST. Complete queries reproduced the 85% warning condition and reported 87.86% value. | ✓ |
| Node.js runtime metrics | RSS remained 912–918 MiB while used heap was 135–163 MiB and external memory 4–6 MiB. This supports a substantial footprint outside live JavaScript heap, but does not identify its allocation mechanism. | ✓ |
| Application logs | Sparse incident-window logs contained no allocation or concurrency diagnostics. They neither confirm nor disprove memory retention or leakage. | ✗ |
| Slack context | The warning was acknowledged without diagnosis or resolution. An earlier processing burst was reported, but its causal connection to this pod's sustained memory remains unverified. | ✗ |
| Kubernetes and profiling | Access failed; termination history, effective configuration, native allocations and process mappings remain unavailable. | ✗ |

### Discrepancies
- The warning uses memory request, not limit; approximately 88% of request is approximately 80% of limit.
- Complete deep-dive queries resolve the earlier trigger-reproduction gap, but do not resolve partial restart evidence or unavailable Kubernetes events.
- Grafana and deep-dive results overlap in telemetry; repeated observations are not independent confirmation of an allocation cause.
- Small heap measurements weaken live-heap accumulation as the dominant explanation. Native leakage versus allocator retention requires same-process profiles across burst and drain.
- Below-historical-p95 memory and absent classified errors do not establish harmlessness. The Cloud Logging URL was unverified and is not supporting evidence.

## Deep Dive Findings

{
  "workload": "conversations-elastic-upstream-sync-throttled-worker",
  "alert_type": "PodMemoryUsageWarning",
  "pass": 3,
  "summary": "Complete historical queries now reproduce the warning condition and identify the incident-time image digest. Post-burst resident-memory retention remains supported; allocator retention versus native-memory leakage remains unresolved.",
  "confidence": {
    "warning_condition": "high",
    "post_burst_retention": "medium",
    "specific_allocation_cause": "low"
  },
  "new_findings": [
    {
      "finding": "Historical metrics queries succeeded with deny_partial_response=1, unlike pass 2.",
      "window_ist": "2026-12-28 11:31–11:36",
      "pod": "conversations-elastic-upstream-sync-throttled-worker-55fcfc7cwg",
      "working_set_mib": [892.45, 900.88],
      "memory_request_mib": 1024,
      "percent_of_request": [87.15, 87.98],
      "interpretation": "Replaying the loaded rule with its pod-label joins and workload aggregation returned values above 85% throughout the five-minute window. At 11:35 IST, 87.8578% rounds to the reported 87.86%. This reproduces the condition, although the original evaluator execution was not retrieved."
    },
    {
      "finding": "Incident-time cAdvisor series identify the running image.",
      "image": "gcr.io/highlevel-backend/marketplace-conversations-elastic-upstream-sync-worker@sha256:f6c6357b3ed1a4feb729f9d89eca486a1692f8c8a39ac6c17bdae67c9f5ed143",
      "cpu_request_cores": 0.5,
      "caveat": "Image identity and resource requests are evidenced by historical telemetry. Image-to-source mapping, deployed environment variables and effective flow control remain unverified."
    },
    {
      "finding": "Runtime memory measurements continue to argue against retained live JavaScript heap as the dominant footprint.",
      "instance": "10.113.38.181:6050",
      "window_ist": "2026-12-28 11:31–11:36",
      "rss_mib": [911.88, 918.11],
      "heap_used_mib": [135.47, 163.49],
      "heap_total_mib": [172.41, 193.94],
      "external_memory_mib": [4.22, 6.32],
      "interpretation": "These measurements support the supplied earlier heap-contraction evidence. RSS minus heap is not an allocation profile and cannot identify a leak owner."
    },
    {
      "finding": "Profiling access remains unusable.",
      "endpoint": "/api/datasources/uid/ffh96k5ad81s0b/health",
      "result": "HTTP 400: unimplemented: 404 Not Found",
      "interpretation": "No native-allocation profiles or process mappings were retrieved. This does not prove stored profiles are absent."
    },
    {
      "finding": "The incident-window log aggregation returned one INFO row and zero matching memory, profiling or concurrency diagnostics.",
      "caveat": "Sparse application logs cannot exclude native retention, termination events or missing instrumentation."
    }
  ],
  "source_assessment": {
    "cached_commit": "d440957c3f4465fb39a54c4140fbdc023384ca0a",
    "configuration": "Production YAML specifies flowControl=80. The worker dispatches throttled-lane events directly to handlers and records outcome counters, not active-handler counts.",
    "limitation": "Cached source and locally installed BaseWorker code do not establish the deployed implementation or measured concurrency."
  },
  "causal_assessment": {
    "supported": "A sustained resident footprint exceeded the request-based warning threshold after an earlier processing burst.",
    "disproof_check": "Small, fluctuating heap and external-memory measurements weaken persistent live-heap accumulation as the dominant explanation.",
    "unresolved": "Allocator-held pages, native allocation retention and burst-dependent leakage remain indistinguishable.",
    "historical_context": "A human-confirmed backlog investigation exists for this workload, but its conclusion does not confirm a memory-allocation cause."
  },
  "next_actions": [
    "Recover profiling access and obtain same-process allocation profiles and memory mappings across a burst and drain.",
    "Verify the identified image's deployed configuration and measure active handlers before changing concurrency.",
    "Do not classify the warning as harmless or change its threshold solely from these findings."
  ],
  "log_queries_used": [
    "SELECT log_level, count() AS n, countIf(match(log,'(?i)oom|heap|allocat|memory|profil|smaps|flow.?control|concurren')) AS diagnostic_rows FROM prod_logs.fluentLogsNewWorkersCluster WHERE timestamp >= toDateTime('2026-12-28 06:01:00') AND timestamp < toDateTime('2026-12-28 06:07:00') AND container_name = 'conversations-elastic-upstream-sync-throttled-worker' GROUP BY log_level"
  ],
  "source_urls": [
    "https://vmalert.platform.prd.msgsndr.net/api/v1/rules",
    "https://grafana.platform.prd.msgsndr.net/d/iRRI_ay4k/crm-master?orgId=1&viewPanel=40&var-team=crm&var-cluster=gke-workers-usc1-prd&var-subTeam=conversations&var-container=conversations-elastic-upstream-sync-throttled-worker&from=1798437660000&to=1798437960000"
  ],
  "log_explorer_urls": [
    {
      "url": "https://grafana.platform.prd.msgsndr.net/explore",
      "datasource_uid": "afure1n2cc3cwd",
      "note": "Run the supplied SQL; this link is not prepopulated."
    }
  ],
  "access_path": "Validated existing Grafana CLI session, read-only VMAlert API, ClickHouse, SQLite and local source inspection.",
  "production_changes": false
}

## Evidence

### Dashboards (incident window)
- [Memory — conversations-elastic-upstream-sync-throttled-worker: older pod stable near 899 MiB](https://grafana.platform.prd.msgsndr.net/d/a4859d4a-1e0a-4ae3-b9b2-d04d366cf29b?orgId=1&var-datasource=ber8nnhvgsjy8f&var-cluster=gke-workers-usc1-prd&var-container=conversations-elastic-upstream-sync-throttled-worker&var-pod_name=All&from=1798428673000&to=1798439473000&viewPanel=30)
- [CPU — conversations-elastic-upstream-sync-throttled-worker: low current utilization](https://grafana.platform.prd.msgsndr.net/d/a4859d4a-1e0a-4ae3-b9b2-d04d366cf29b?orgId=1&var-datasource=ber8nnhvgsjy8f&var-cluster=gke-workers-usc1-prd&var-container=conversations-elastic-upstream-sync-throttled-worker&var-pod_name=All&from=1798428673000&to=1798439473000&viewPanel=16)

### Related incidents
- [CPU requests reportedly doubled — 24 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1798129132402089)
- [Related upstream-sync production pipeline succeeded — 24 Dec](https://gohighlevel.slack.com/archives/G01FL9T6UGL/p1798131143637439)
- [Import-driven backlog and recovery reported — 26 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1798270331921509?thread_ts=1798260764.093269)
- [Earlier CPU burst reportedly recovered — 28 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1798408734331749)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 1206.0s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 2.9s | ✓ |
| grafana-worker | worker | 205.2s | ✓ |
| kubectl-worker | worker | 54.9s | ✓ |
| log-explorer-worker | worker | 150.7s | ✓ |
| slack-worker | worker | 96.2s | ✓ |
| triage | worker | 14.1s | ✓ |
| triage_llm_ranking | decision | 35.1s | ✓ |
| deep_dive_pass_1 | worker | 291.5s | ✓ |
| follow_up_check | decision | 9.7s | ✓ |
| deep_dive_pass_2 | worker | 163.7s | ✓ |
| follow_up_check | decision | 11.3s | ✓ |
| deep_dive_pass_3 | worker | 150.0s | ✓ |
| cross_validation | worker | 20.7s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I11CME6VJA3MC|#145503 PodMemoryUsageWarning>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=15733886712733289648&alert_id=17506745859199969679|source>*) summary: Workload Memory Usage Above Warning Threshold dashboard: <https://grafana.platform.prd.msgsndr.net/d/iRRI_ay4k/crm-master?orgId=1&viewPanel=40&var-team=crm&var-cluster=gke-workers-usc1-prd&var-subTeam=conversations&var-container=conversations-elastic-upstream-sync-throttled-worker&from=now-180m&to=now|here> threshold: 85% description: Workload: conversations-elastic-upstream-sync-throttled-worker, Cluster: gke-workers-usc1-prd current_value: 87.86% *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I11CME6VJA3MC|#145503 PodMemoryUsageWarning>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=15733886712733289648&amp;alert_id=17506745859199969679|source>*) summary: Workload Memory Usage Above Warning Threshold dashboard: <https://grafana.platform.prd.msgsndr.net/d/iRRI_ay4k/crm-master?orgId=1&amp;viewPanel=40&amp;var-team=crm&amp;var-cluster=gke-workers-usc1-prd&amp;var-subTeam=conversations&amp;var-container=conversations-elastic-upstream-sync-throttled-worker&amp;from=now-180m&amp;to=now|here> threshold: 85% description: Workload: conversations-elastic-upstream-sync-throttled-worker, Cluster: gke-workers-usc1-prd current_value: 87.86%
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-28T06:45:18.964Z*