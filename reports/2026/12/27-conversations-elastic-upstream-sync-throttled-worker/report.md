# Alert Investigation: Unknown

**Investigation ID**: inv-2026-12-27-c0a43c43
**Workload**: conversations-elastic-upstream-sync-throttled-worker
**Container**: conversations-elastic-upstream-sync-throttled-worker
**Cluster**: gke-workers-usc1-prd
**Channel**: slack
**Detected**: 2026-12-26T22:05:12.133Z
**Status**: delivering

## Root Cause

**Summary**: Evidence supports a transient backlog in an intentionally capacity-constrained overflow lane, with recovery corroborated by queue telemetry and Slack. Contact imports are a plausible human-reported trigger, but neither that trigger nor the bottleneck causing elevated CPU is independently established. Verify tenant import timing, deployed capacity, CPU throttling and handler outcomes before changing capacity or disabling the alert.
**Confidence**: medium
**Category**: capacity_constraint_suspected

## Triage

**Primary Anomaly**: cpu_high
**Details**: Alert-reported CPU was 115.7% versus an 85% warning threshold; utilization denominator and baseline remain unverified. Slack attributes the burst to contact imports, reporting five busy overflow pods, approximately 417k backlogged messages and recovery without failures. Metrics, logs and Kubernetes access were unavailable, so causation and recovery lack independent confirmation. No historical candidate establishes a matching RCA; shared Unknown categories are insufficient.
**Anomalous**: Yes
**Deep Dive Direction**: YES — The triage direction remains correct: arrivals exceeded sustained acknowledgement throughput across five active containers, and backlog recovery is confirmed. Contact imports remain an unverified trigger.

Need tenant-level import events and application processing outcomes, dependency latency, CPU throttling and live alert/HPA configuration, recent deployment/config changes, and a seven-day baseline to establish the trigger and explain the throughput ceiling.

## Cross-Validation

**Confidence**: medium

| Source | Finding | Agrees |
|--------|---------|--------|
| Cloud Monitoring findings | Backlog peaked at 417,062 messages with maximum age 585 seconds and subsequently drained, corroborating Slack's queue-impact and recovery observations. These metrics do not establish successful downstream updates. | ✓ |
| Slack discussion | Reports five busy overflow pods and attributes the burst to contact imports. Import attribution and claims of no failures lack independent confirmation. | ✓ |
| Source code and cached configuration | Supports deliberate overflow isolation and bounded processing capacity. The checkout does not establish incident-time replica limits or the actual processing bottleneck. | ✓ |
| Live vmalert configuration | CPU utilization is relative to requests: 115.7% does not prove CPU-limit saturation or throttling. Incident-time rule configuration was not verified. | ✓ |

### Discrepancies
- Initial triage's unavailable denominator and recovery evidence were partially superseded by deep-dive findings.
- Cached CPU request is 250m versus a previously reported measurement of 500m; deployed resources remain unresolved.
- Acknowledgements can include skipped events and tolerated errors, so queue drainage cannot substantiate Slack's claim of no failures.
- Grafana, application logs and Kubernetes evidence were unavailable; missing series do not exclude throttling, dependency latency or deployment changes.
- Falsification checks confirm the CONTACT path uses Firestore and Elasticsearch, but no incident-time dependency or tenant-import evidence distinguishes CPU pressure from slow processing. Larger prior bursts establish recurrence, not harmlessness.

## Deep Dive Findings

{
  "status": "partially_verified",
  "workload": "conversations-elastic-upstream-sync-throttled-worker",
  "alert_type": "CPUUsageAboveWarning",
  "incident_window_ist": "2026-12-27 03:00–05:00",
  "assessment": {
    "confidence": "medium",
    "causal_chain": "Overflow arrivals exceeded sustained acknowledgement throughput while CPU approached the previously measured aggregate limit. Backlog drained when arrivals subsided. Source code supports an intentionally capacity-capped overflow lane; contact imports remain a human-reported, independently unverified trigger.",
    "unresolved": "The exact processing bottleneck, affected tenants and successful downstream search updates remain unverified."
  },
  "new_findings": [
    {
      "finding": "The live CPU alert denominator is CPU requests, not limits.",
      "evidence": "vmalert divides aggregate container CPU sum_irate by aggregate kube_pod_container_resource_requests for CPU, grouped by cluster, container, team and sub_team. Threshold is 0.85, duration 300 seconds, evaluation interval 60 seconds.",
      "implication": "115.7% means usage above requested CPU; it does not independently demonstrate throttling or exceeding the CPU limit.",
      "limitation": "Current configuration was verified; incident-time rule history and exact recording-rule samples were unavailable.",
      "source": "https://vmalert.platform.prd.msgsndr.net/api/v1/alert?group_id=14158143755521728932&alert_id=10048562998515326704"
    },
    {
      "finding": "Source code confirms deliberate overflow isolation.",
      "evidence": "The main lane diverts events exceeding a configurable default of 1,000 events per location per 60 seconds. The throttled lane skips that check. Cached production YAML specifies maxReplicas=5 and flowControl=80 to bound Elasticsearch write pressure.",
      "limitation": "The inspected December 24 checkout is not proof of deployed configuration. Its 250m CPU request differs from the previous pass's measured 500m request."
    },
    {
      "finding": "Earlier bursts were substantially larger.",
      "evidence": {
        "2026-12-23": {
          "maximum_backlog": 535007,
          "maximum_age_seconds": 1418
        },
        "2026-12-24": {
          "maximum_backlog": 1484527,
          "maximum_age_seconds": 3629
        },
        "2026-12-26": {
          "maximum_backlog": 6162953,
          "maximum_age_seconds": 5130
        },
        "2026-12-27_through_0500_IST": {
          "maximum_backlog": 417062,
          "maximum_age_seconds": 585
        }
      },
      "interpretation": "This was a recurring overflow pattern, not the largest observed episode. Recurrence does not establish harmlessness.",
      "coverage": "Queried December 19 21:30 UTC through December 26 23:30 UTC using five-minute aggregates. Queue telemetry begins December 22; publish telemetry begins December 23. Missing earlier data prevents a complete seven-day baseline."
    },
    {
      "finding": "Acknowledgements cannot establish zero processing failures or successful search updates.",
      "evidence": "Inspected code acknowledges invalid and unknown-model events. CONTACT handling also returns successfully for missing contacts or conversations and tolerates Elasticsearch 404 responses.",
      "dependencies": "The CONTACT path reads contact data, queries Firestore conversations and conditionally updates Elasticsearch.",
      "limitation": "Application outcome counters, tenant-level import records and dependency latency were inaccessible."
    },
    {
      "finding": "Live HPA and CPU throttling remain unverified.",
      "evidence": "Cloud Monitoring exposes HPA and CFS-throttling metric descriptors, but incident queries returned no matching series, including retries without the cluster filter. Slack deployment searches found no matching announcement in the checked December 25–27 window.",
      "limitation": "Missing series and search results do not prove absence of throttling, scaling constraints or deployment changes."
    }
  ],
  "log_queries_used": [
    {
      "backend": "Grafana ClickHouse",
      "query": "SELECT log_level, count() AS n FROM prod_logs.fluentLogsNewWorkersCluster WHERE timestamp >= '2026-12-26 21:30:00' AND timestamp < '2026-12-26 23:30:00' AND deployment_name = 'conversations-elastic-upstream-sync-throttled-worker' GROUP BY log_level",
      "result": "Blocked by HTTP 401; automatic Chrome-cookie recovery failed. No log evidence obtained."
    }
  ],
  "log_explorer_urls": [],
  "access_paths": {
    "metrics": "Cloud Monitoring REST API using existing gcloud authentication",
    "alert_configuration": "Direct read-only vmalert API",
    "slack": "Native Slack connector; original alert thread and human explanation reread",
    "logs": "Grafana skill CLI; authentication blocked"
  },
  "sources": {
    "human_context": "https://gohighlevel.slack.com/archives/C097UPY34QJ/p1798359421820929",
    "subscription": "https://console.cloud.google.com/cloudpubsub/subscription/detail/conversations-elastic-upstream-throttled-events-sub?project=highlevel-backend",
    "source_checkout": "/Users/himanshu.bhutani/Workspace/mb-himanshu-date-updated",
    "source_commit": "ac1c87e102cbb6bb5e90f513be6413115d275226"
  },
  "recommended_next_action": "Restore Grafana access, correlate tenant import records with diverted CONTACT events, and measure handler outcomes plus Firestore/Elasticsearch latency. Verify deployed HPA and CFS throttling before increasing capacity or disabling the CPU alert.",
  "changes_made": false
}

## Evidence

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.type%3D%22k8s_container%22%0Aresource.labels.container_name%3D%22conversations-elastic-upstream-sync-throttled-worker%22%0Aseverity%3E%3DERROR;timeRange=2026-12-26T22%3A00%3A00Z%2F2026-12-26T22%3A10%3A00Z?project=highlevel-backend)

### Related incidents
- [Alert discussion attributes CPU bursts to contact imports — 27 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1798359421820929)
- [Critical CPU alert for the same workload and burst — 27 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1798323144190549)
- [Previous contact-import backlog and delayed search updates — 26 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1798270331921509)
- [Related upstream-sync production pipeline succeeded — 24 Dec](https://gohighlevel.slack.com/archives/G01FL9T6UGL/p1798131143637439)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 973.8s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 123.9s | ✗ grafana: expired |
| grafana-worker | worker | 23.9s | ✓ |
| kubectl-worker | worker | 54.4s | ✓ |
| log-explorer-worker | worker | 65.9s | ✓ |
| slack-worker | worker | 87.9s | ✓ |
| triage | worker | 11.7s | ✓ |
| triage_llm_ranking | decision | 30.5s | ✓ |
| deep_dive_pass_1 | worker | 131.3s | ✓ |
| follow_up_check | decision | 11.0s | ✓ |
| deep_dive_pass_2 | worker | 146.1s | ✓ |
| follow_up_check | decision | 9.6s | ✓ |
| deep_dive_pass_3 | worker | 256.5s | ✓ |
| cross_validation | worker | 21.1s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I5LS4M7XU731B|#145049 CPUUsageAboveWarning>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=14158143755521728932&alert_id=10048562998515326704|source>*) summary: Wokrload CPU Usage Above Warning Threshold dashboard: <https://grafana.platform.prd.msgsndr.net/d/iRRI_ay4k/crm-master?orgId=1&viewPanel=16&var-team=crm&var-cluster=gke-workers-usc1-prd&var-subTeam=conversations&var-container=conversations-elastic-upstream-sync-throttled-worker&from=now-180m&to=now|here> threshold: 85% description: Workload: conversations-elastic-upstream-sync-throttled-worker Cluster: gke-workers-usc1-prd current_value: 115.7% :package: Showing the last alert only out of 4 total. Visit <https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I5LS4M7XU731B|the plugin page> to see them all. *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I5LS4M7XU731B|#145049 CPUUsageAboveWarning>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=14158143755521728932&amp;alert_id=10048562998515326704|source>*) summary: Wokrload CPU Usage Above Warning Threshold dashboard: <https://grafana.platform.prd.msgsndr.net/d/iRRI_ay4k/crm-master?orgId=1&amp;viewPanel=16&amp;var-team=crm&amp;var-cluster=gke-workers-usc1-prd&amp;var-subTeam=conversations&amp;var-container=conversations-elastic-upstream-sync-throttled-worker&amp;from=now-180m&amp;to=now|here> threshold: 85% description: Workload: conversations-elastic-upstream-sync-throttled-worker Cluster: gke-workers-usc1-prd current_value: 115.7% :package: Showing the last alert only out of 4 total. Visit <https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I5LS4M7XU731B|the plugin page> to see them all.
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-27T23:15:49.484Z*