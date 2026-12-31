# Alert Investigation: Unknown

**Investigation ID**: inv-2026-12-31-0e2c7e7e
**Workload**: conversations-elastic-indexing-throttled-worker
**Container**: conversations-elastic-indexing-throttled-worker
**Cluster**: gke-workers-usc1-prd
**Channel**: slack
**Detected**: 2026-12-31T10:12:35.914Z
**Status**: delivering

## Root Cause

**Summary**: Elevated CPU coincided with increased explicit nacks and reduced acknowledgement throughput while backlog drained. The initiating publisher activity and processing bottleneck remain unknown; retries, lock contention and historical mass deletions are unconfirmed hypotheses.
**Confidence**: low
**Category**: undetermined

## Triage

**Primary Anomaly**: cpu_high
**Details**: CPU warning reported 87.98% against an 85% threshold at 15:42:35 IST on 31 Dec. CPU baseline and utilization denominator remain unverified because Grafana access failed. WARNING logs peaked at 542/min, below an earlier 581/min peak; this does not establish an unusual error surge. Kubernetes and application-log access were blocked.
**Anomalous**: Yes
**Deep Dive Direction**: YES — The triage direction remains correct: investigate the earlier backlog buildup and why CPU rose during draining while delivery and acknowledgement rates fell. Incoming traffic exceeded acknowledgements; the initiating operation and CPU cause remain unverified. PR #41375 cannot explain the initial buildup.

Needed: tenant/publisher activity around 30 Dec 19:30–20:45 IST; WARNING/error contents, handler outcomes and explicit nacks; processing durations, CFS throttling, CPU baseline/denominator, live replica counts and deployed revision.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Cloud Monitoring: CPU | CPU reached 85.21% of request and 77.47% of limit in the five-minute window ending 15:45 IST, supporting elevated CPU near the alert but not identifying its cause. | ✓ |
| Cloud Monitoring: Pub/Sub | Between windows ending 15:25 and 15:45 IST, acknowledgements fell approximately 43% while nacks increased from 1,053 to 2,320. This correlates retries and reduced throughput with rising CPU; causal direction remains unverified. | ✓ |
| Cloud Monitoring: log counts | The nearby WARNING peak of 542/min was below an earlier 581/min peak. Counts do not establish an unusual error surge or identify failed processing. | ✗ |
| Slack context | The current thread contains no diagnosis. Historical mass deletions suggest a candidate trigger, but no evidence connects them to this incident. Reported deployment of PR #41375 occurred after initial backlog buildup. | ✗ |
| Local source inspection | Lock-acquisition failures can leave messages unacknowledged, but deployed code and incident handler outcomes were not verified. This does not establish the origin of explicit nacks. | ✗ |

### Discrepancies
- No two independent sources establish the causal chain; CPU and Pub/Sub measurements corroborate concurrent symptoms only.
- The alert's 87.98% and measured 85.21% use potentially different windows or denominators; the alert rule remains unverified.
- Daily CPU averages are not matched time-of-day baselines. One observed pod does not establish replica availability or capacity.
- Grafana, application logs and Kubernetes access were blocked. Missing results cannot exclude throttling, restarts, dependency failures or deployment effects.
- Falsification: PR #41375 cannot explain buildup preceding its reported deployment. Retry or lock-contention attribution requires incident handler outcomes and matched baseline comparisons; neither is available.

## Deep Dive Findings

{
  "status": "partially_verified",
  "workload": "conversations-elastic-indexing-throttled-worker",
  "root_cause_confidence": "low",
  "summary": "Explicit nacks and elevated CPU are now verified. During draining, acknowledgement throughput fell while CPU and nacks increased. The initiating tenant operation and specific processing bottleneck remain unidentified.",
  "new_findings": {
    "cpu": {
      "source": "Cloud Monitoring REST using existing gcloud authentication",
      "request_cores": 1,
      "limit_cores": 1.1,
      "five_minute_window_ending_ist": "2026-12-31 15:45",
      "request_utilization_percent": 85.21,
      "limit_utilization_percent": 77.47,
      "qualification": "Confirms elevated CPU near the alert. The alert rule's denominator remains unverified; average utilization below the limit does not exclude throttling."
    },
    "aligned_drain_metrics": {
      "aggregation": "Five-minute windows; counts are messages, including repeated nacks",
      "observations": [
        {
          "window_end_ist": "2026-12-31 15:25",
          "delivered": 17880,
          "acknowledged": 17850,
          "nacked": 1053,
          "cpu_request_percent": 64.19
        },
        {
          "window_end_ist": "2026-12-31 15:45",
          "delivered": 10400,
          "acknowledged": 10245,
          "nacked": 2320,
          "cpu_request_percent": 85.21
        }
      ],
      "interpretation": "Acknowledgements fell approximately 43% while CPU rose and nacks more than doubled. This supports investigating processing inefficiency or retries, but does not identify the failing handler."
    },
    "buildup_nacks": {
      "window_ist": "2026-12-30 19:30–20:45",
      "nacked_messages": 16312,
      "delivered_messages": 252578,
      "nacks_per_delivery_percent": 6.46,
      "qualification": "Repeated nacks count repeatedly; this is not a unique-message failure percentage. Explicit retries were present, but do not establish the cause of incoming topic growth."
    },
    "cpu_baseline": {
      "aggregation": "Means of 30-minute request-utilization samples, grouped by UTC date",
      "dec_25_to_30_daily_mean_range_percent": [12.12, 45.85],
      "dec_31_partial_day_mean_percent": 64.44,
      "qualification": "CPU was elevated against preceding daily averages; this is not a matched time-of-day comparison."
    },
    "pod_and_source": {
      "observed_pod": "conversations-elastic-indexing-throttled-worker-86d7df5c96qxvd8",
      "finding": "One pod supplied CPU metrics throughout the queried seven-day window. This does not verify desired or ready replica counts, restarts, or deployed image.",
      "local_source": "The handler bypasses location rate limiting for the throttled subscription; lock acquisition failures exclude affected messages from processing and leave them unacknowledged.",
      "qualification": "Local code identifies a candidate failure path, not proof that current warnings or nacks came from it."
    }
  },
  "causality_assessment": {
    "supported": "Previously observed publishing exceeded acknowledgements during buildup. Current measurements additionally confirm explicit retries and reduced acknowledgement throughput during elevated CPU.",
    "not_established": [
      "Responsible tenant, publisher operation, or duplicate-publication mechanism.",
      "Warning/error contents and actual handler outcomes.",
      "Processing durations or CFS throttling causing reduced throughput.",
      "Live desired/ready replicas and deployed revision."
    ],
    "pr_41375": "The supplied deployment chronology remains too late to explain initial buildup."
  },
  "access_and_limitations": {
    "grafana": "Session validation returned HTTP 401; automatic Chrome-cookie refresh failed. Consequently ClickHouse application logs remain unavailable through this path.",
    "cloud_monitoring": "CPU and Pub/Sub metrics succeeded. CFS metric descriptors exist, but workload-filtered queries returned no series; handler metric descriptor lookup returned none.",
    "slack": "Native connector rechecked the alert thread: only the responder invitation remains. Searches did not establish tenant attribution.",
    "delegation": "Subagent launch failed because executor thread context was unavailable."
  },
  "log_queries_used": [],
  "log_explorer_urls": [],
  "sources": [
    "https://gohighlevel.enterprise.slack.com/archives/C097UPY34QJ/p1798711955914029",
    "https://console.cloud.google.com/cloudpubsub/subscription/detail/elastic-indexing-conversations-throttled-events-sub?project=highlevel-backend"
  ],
  "next_action": "Restore Grafana/ClickHouse access, then correlate tenant and operation fields at buildup with handler outcomes, batch durations and lock-failure counters during the CPU rise. Verify deployed configuration before proposing capacity or code changes."
}

## Evidence

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.type%3D%22k8s_container%22%0Aresource.labels.container_name%3D%22conversations-elastic-indexing-throttled-worker%22%0Aresource.labels.cluster_name%3D%22gke-workers-usc1-prd%22%0Aseverity%3E%3DERROR;timeRange=2026-12-31T10%3A02%3A00Z%2F2026-12-31T10%3A12%3A00Z?project=highlevel-backend)

### Related incidents
- [Same worker: mass contact deletions reported during CPU warning — 29 Dec](https://gohighlevel.enterprise.slack.com/archives/C097UPY34QJ/p1798544117319639)
- [Duplicate conversation-index writes removal reported deployed — 31 Dec](https://gohighlevel.enterprise.slack.com/archives/C0CL7RPDKUH/p1798606707679379)
- [Conversations-search CPU alert attributed to duplicate writes — 30–31 Dec](https://gohighlevel.enterprise.slack.com/archives/C097UPY34QJ/p1798647180669629)
- [Upstream sync worker production pipeline succeeded — 30 Dec](https://gohighlevel.enterprise.slack.com/archives/G01FL9T6UGL/p1798607263405809)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 990.2s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 123.6s | ✗ grafana: expired |
| grafana-worker | worker | 28.4s | ✓ |
| kubectl-worker | worker | 70.5s | ✓ |
| log-explorer-worker | worker | 84.6s | ✓ |
| slack-worker | worker | 107.3s | ✓ |
| triage | worker | 15.4s | ✓ |
| triage_llm_ranking | decision | 33.9s | ✓ |
| deep_dive_pass_1 | worker | 181.9s | ✓ |
| follow_up_check | decision | 12.2s | ✓ |
| deep_dive_pass_2 | worker | 131.0s | ✓ |
| follow_up_check | decision | 13.8s | ✓ |
| deep_dive_pass_3 | worker | 163.6s | ✓ |
| cross_validation | worker | 23.9s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IT79Q2WUMZ52H|#145901 CPUUsageAboveWarning>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=14158143755521728932&amp;alert_id=11556302012937806477|source>*) summary: Wokrload CPU Usage Above Warning Threshold dashboard: <https://grafana.platform.prd.msgsndr.net/d/iRRI_ay4k/crm-master?orgId=1&amp;viewPanel=16&amp;var-team=crm&amp;var-cluster=gke-workers-usc1-prd&amp;var-subTeam=conversations&amp;var-container=conversations-elastic-indexing-throttled-worker&amp;from=now-180m&amp;to=now|here> threshold: 85% description: Workload: conversations-elastic-indexing-throttled-worker Cluster: gke-workers-usc1-prd current_value: 87.98% *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IT79Q2WUMZ52H|#145901 CPUUsageAboveWarning>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=14158143755521728932&amp;alert_id=11556302012937806477|source>*) summary: Wokrload CPU Usage Above Warning Threshold dashboard: <https://grafana.platform.prd.msgsndr.net/d/iRRI_ay4k/crm-master?orgId=1&amp;viewPanel=16&amp;var-team=crm&amp;var-cluster=gke-workers-usc1-prd&amp;var-subTeam=conversations&amp;var-container=conversations-elastic-indexing-throttled-worker&amp;from=now-180m&amp;to=now|here> threshold: 85% description: Workload: conversations-elastic-indexing-throttled-worker Cluster: gke-workers-usc1-prd current_value: 87.98%
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-31T10:28:20.175Z*