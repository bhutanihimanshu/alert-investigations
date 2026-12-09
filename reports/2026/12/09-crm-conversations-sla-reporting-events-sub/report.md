# Alert Investigation: PubSubOldestUnackedAge

**Investigation ID**: inv-2026-12-09-4ca9d0d3
**Workload**: crm-conversations-sla-reporting-events-sub
**Container**: crm-conversations-sla-reporting-events-sub
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-09T15:22:38.627Z
**Status**: delivering

## Root Cause

**Summary**: Queue lag is confirmed, but its trigger remains undetermined. Continued acknowledgements rule out a complete processing halt at the measured time; dead-lettering establishes exhausted deliveries for some messages but does not explain the broader backlog. Corrected-worker logs and incident-versus-baseline processing latency are required to distinguish retries, dependency delays and insufficient throughput.
**Confidence**: low
**Category**: undetermined

## Triage

**Primary Anomaly**: none
**Details**: Confirmed queue lag: oldest age reached 2197s versus the 1800s threshold at 20:52 IST. Backlog grew from 483 to 41825 between 20:01 and 20:58 IST despite continued acknowledgements; 29 messages were dead-lettered. CPU, memory, traffic and error spikes remain unverified. Historical candidate inv-2026-07-06-fe4646b2 matches the subscription and accumulating-backlog pattern, but its ClickHouse throughput bottleneck is not established here; observed acknowledgements of 4426/min exceed that incident's approximately 2400/min ceiling.
**Anomalous**: Yes
**Deep Dive Direction**: YES — Triage direction remains correct: prioritize consumer processing/acknowledgement delay. CPU saturation, crash loops and an onset rollout are unsupported; ClickHouse remains unproven.

Need corrected-worker logs and delivery-attempt patterns, ClickHouse insert latency/errors versus baseline around 20:04–20:10 IST, deployed-image verification, live HPA conditions and memory telemetry to establish root cause.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Cloud Monitoring Pub/Sub metrics | Confirmed lag: oldest age reached 2197s against an 1800s threshold at 20:52 IST. Backlog increased from 483 to 41825 while acknowledgements continued; 29 messages were dead-lettered. These establish delayed processing, not its cause. | ✓ |
| Cloud Monitoring memory telemetry | Maximum reported usage was 171.4 MiB against an observed 282 MiB limit (60.8%). Minute-resolution telemetry does not support sustained memory saturation. | ✓ |
| Application logs, Grafana and Kubernetes | Access failures prevented independent confirmation of the causal mechanism, delivery attempts, ClickHouse latency, deployed image and HPA conditions. | ✗ |

### Discrepancies
- No root-cause hypothesis has support from two independent sources; repeated summaries of Cloud Monitoring data are not independent corroboration.
- Initial log queries used incorrect container identities. The corrected worker query failed; empty results and false flags cannot establish absence of errors, retries or infrastructure impact.
- Local configuration specifies a 512 MiB memory limit; live telemetry reports 282 MiB. Deployed configuration remains unverified.
- Low CPU, zero restarts and acknowledgement latency are referenced as prior findings without supporting measurements in the supplied evidence.
- Falsification checks weaken historical ClickHouse-throughput and memory-saturation hypotheses: acknowledgements reached 4426/min versus the historical approximately 2400/min ceiling, and observed memory stayed below the limit. Neither check excludes other processing bottlenecks.

## Deep Dive Findings

{
  "status": "partial",
  "workload": "crm-conversations-sla-reporting-events-sub",
  "rootCause": null,
  "conclusion": "New telemetry does not support container memory saturation. Consumer processing or acknowledgement delay remains the leading direction; ClickHouse causation and poison-message retries remain unverified.",
  "newFindings": {
    "memory": {
      "source": "Cloud Monitoring REST using existing gcloud authentication",
      "container": "crm-conversations-sla-reporting-worker",
      "date": "2026-12-09",
      "timezone": "Asia/Kolkata",
      "window": "19:55–21:05",
      "observedContainers": 40,
      "maximumCombinedUsedMiB": 171.4,
      "liveLimitMiB": 282,
      "limitVerificationWindow": "20:00–20:10",
      "maximumUsagePercentOfObservedLimit": 60.8,
      "interpretation": "Memory saturation is unsupported by minute-resolution telemetry. Brief unsampled spikes remain possible.",
      "configurationDiscrepancy": "Local production values specify memory limit 512; live telemetry reports 282 MiB. Repository configuration cannot substitute for deployed configuration."
    },
    "logs": {
      "status": "blocked",
      "correctedWorkerFilterUsed": true,
      "result": "Grafana ClickHouse histogram request failed during login refresh with ECONNRESET.",
      "deliveryAttempts": "Unassessed; no entries retrieved.",
      "clickhouseInsertLatencyAndErrors": "Unassessed; incident-versus-baseline comparison unavailable."
    },
    "deploymentAndHpa": {
      "status": "blocked",
      "result": "The gke-workers-usc1-prd Kubernetes API reset connections.",
      "deployedImage": null,
      "liveHpaConditions": null
    }
  },
  "evidenceBoundaries": [
    "Backlog, acknowledgement latency, low CPU and zero restarts are supplied prior-pass findings, not remeasured here.",
    "No new evidence establishes ClickHouse failures, retry identities, an onset rollout or CPU saturation.",
    "Both required parallel-agent launches failed with a thread-store error.",
    "Outside-sandbox Grafana and Kubernetes retries were rejected with 'approval request failed'."
  ],
  "logQueriesUsed": [
    {
      "backend": "Grafana ClickHouse",
      "status": "failed_before_results",
      "sql": "SELECT toStartOfMinute(timestamp) AS minute, log_level, count() AS events FROM prod_logs.fluentLogsAllClusters WHERE timestamp >= '2026-12-09 14:30:00' AND timestamp < '2026-12-09 14:40:00' AND deployment_name = 'crm-conversations-sla-reporting-worker' GROUP BY minute, log_level ORDER BY minute"
    }
  ],
  "evidenceLogs": [],
  "logExplorerUrls": [],
  "nextCheck": "Restore Grafana connectivity to compare corrected-worker ERROR logs, delivery attempts and ClickHouse insert latency at 20:04–20:10 IST against baseline. Verify deployed image and HPA conditions when Kubernetes access returns.",
  "productionChangesMade": false,
  "messagesPosted": false
}

## Evidence

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.labels.container_name%3D%22crm-conversations-sla-reporting%22%0Aseverity%3E%3DERROR%0AjsonPayload.message%3D~%22SLA%20Reporting%7CDEADLINE_EXCEEDED%7CECONNREFUSED%7Ctimeout%22;timeRange=2026-12-09T14%3A30%3A00Z%2F2026-12-09T15%3A30%3A00Z?project=highlevel-backend)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 12

**Total worker time**: 846.3s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 9.4s | ✗ grafana: unknown |
| grafana-worker | worker | 41.8s | ✓ |
| kubectl-worker | worker | 96.9s | ✓ |
| log-explorer-worker | worker | 107.2s | ✓ |
| triage | worker | 19.5s | ✓ |
| triage_llm_ranking | decision | 35.5s | ✓ |
| deep_dive_pass_1 | worker | 189.5s | ✓ |
| follow_up_check | decision | 14.8s | ✓ |
| deep_dive_pass_2 | worker | 164.0s | ✓ |
| follow_up_check | decision | 15.0s | ✓ |
| deep_dive_pass_3 | worker | 126.5s | ✓ |
| cross_validation | worker | 26.1s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IINPQGLV2EV6C|#142754 Pubsub Oldest Unacked Messages age above 30mins>* via CRM-conversations (*<https://grafana.platform.prd.msgsndr.net/alerting/grafana/demqv0uteacjkf/view?orgId=1|source>*) AlertValues: Doc for this alert: <http://platform.docs/alerts/pubsub-unacked-age/> Hey, looks like the age of the Oldest Unacked message in the below subscription has gone above the configured threshold. :chart_with_upwards_trend: Subscription: crm-conversations-sla-reporting-events-sub Age of the Oldest Unacked Messages(seconds): 2077 GCP Link: <https://console.cloud.google.com/cloudpubsub/subscription/detail/crm-conversations-sla-reporting-events-sub?project=highlevel-backend> *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IINPQGLV2EV6C|#142754 Pubsub Oldest Unacked Messages age above 30mins>* via CRM-conversations (*<https://grafana.platform.prd.msgsndr.net/alerting/grafana/demqv0uteacjkf/view?orgId=1|source>*) AlertValues: Doc for this alert: <http://platform.docs/alerts/pubsub-unacked-age/> Hey, looks like the age of the Oldest Unacked message in the below subscription has gone above the configured threshold. :chart_with_upwards_trend: Subscription: crm-conversations-sla-reporting-events-sub Age of the Oldest Unacked Messages(seconds): 2077 GCP Link: <https://console.cloud.google.com/cloudpubsub/subscription/detail/crm-conversations-sla-reporting-events-sub?project=highlevel-backend>
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-09T15:39:45.943Z*