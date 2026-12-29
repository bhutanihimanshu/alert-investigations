# Alert Investigation: HighCPU

**Investigation ID**: inv-2026-12-29-2f002ff3
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: conversations-search
**Channel**: slack
**Detected**: 2026-12-29T14:12:32.418Z
**Status**: delivering

## Root Cause

**Summary**: Undetermined. No proposed cause meets the two-independent-source requirement or establishes trigger → workload pressure → CPU anomaly. Restore telemetry access and correlate node metrics with deletion activity, search load and shard distribution; customer impact and recovery remain unknown.
**Confidence**: low
**Category**: unknown

## Triage

**Primary Anomaly**: cpu_high
**Details**: Alert reports 88.31% CPU on conversations-search OpenSearch node a6Z5yRm6S4qDUxZ6h4R9Og at 2026-12-29 19:42:32 IST. Metrics were unavailable, so abnormality, duration, impact and recovery remain unverified. CRM-conversations is a team label, not a validated Kubernetes container; empty GCP results provide no health evidence. Historical causes are leads only; none matches with sufficient current evidence.
**Anomalous**: Yes
**Deep Dive Direction**: YES — the triage direction remains correct; no evidence points elsewhere. Root cause remains unverified because TLS failures blocked data collection.

Need incident-window AWS CloudWatch/OpenSearch metrics and a seven-day baseline: node versus fleet CPU, search/indexing rates, latency, rejections, JVM pressure, merges, shard placement and hot threads. Confirm bulk-deletion overlap, customer impact and recovery; the earlier declining backlog does not establish causation.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Grafana | TLS failures prevented metric retrieval. Reported CPU of 88.31%, baseline deviation, duration and impact remain unverified. | ✗ |
| Slack | Confirms the alert notification, but contains no diagnosis or recovery confirmation. Earlier bulk deletions and historical shard imbalance are unverified causal leads. | ✗ |
| GCP logs and Kubernetes | Checks did not target a validated mapping for the AWS OpenSearch node. Empty results provide no evidence about its health or CPU cause. | ✗ |
| Deep dive | Reconfirmed collection failures and Slack context; obtained no independent incident-window telemetry supporting a causal mechanism. | ✗ |

### Discrepancies
- Triage marks isAnomalous=true, although abnormality against a baseline remains unverified.
- The initial Grafana timestamp blocker was resolved by Slack: 2026-12-29 19:42:32 IST (14:12:32 UTC). Connectivity remained blocked.
- Log findings marked false or none represent unassessed conditions, not confirmed absence.
- Repeated Slack reads and repeated alert values are not independent causal corroboration.
- Falsification check remains incomplete: declining indexing backlog weakens sustained deletion-pressure attribution, but neither confirms nor excludes later merge work. Incident-window indexing, merge, search and node-versus-fleet metrics are required.

## Deep Dive Findings

{
  "status": "blocked",
  "resource": {
    "domain": "conversations-search",
    "node": "a6Z5yRm6S4qDUxZ6h4R9Og",
    "alert_time_ist": "2026-12-29T19:42:32+05:30",
    "reported_cpu_percent": 88.31,
    "cpu_independently_verified": false
  },
  "findings": [
    {
      "finding": "Re-fetched the complete alert thread. Its sole reply remains an automated responder invitation; no diagnosis, impact assessment or recovery confirmation is present.",
      "source": "https://gohighlevel.slack.com/archives/C097UPY34QJ/p1798553552418399"
    },
    {
      "finding": "Re-fetched the 17:14 IST bulk-deletion observation. It reports approximately 235k contact deletions across two sub-accounts and indexing backlog declining from approximately 83k to 13k. This predates the CPU alert by 2 hours 28 minutes; overlap and causation remain unverified.",
      "source": "https://gohighlevel.slack.com/archives/C097UPY34QJ/p1798544654301369"
    },
    {
      "finding": "Grafana session validation against the current hostname failed before TLS establishment. An independent curl probe reproduced the TLS failure. Authentication validity could not be assessed.",
      "endpoint": "https://grafana.platform.prd.msgsndr.net/api/org"
    },
    {
      "finding": "Read-only SQLite lookup found earlier conversations-search CPU investigations whose causal mechanisms also remained unverified. They do not confirm the cause of this incident."
    }
  ],
  "assessment": {
    "root_cause": null,
    "confidence": "low",
    "node_vs_fleet_cpu": "unverified",
    "seven_day_baseline": "unverified",
    "search_indexing_rates_and_latency": "unverified",
    "rejections_and_jvm_pressure": "unverified",
    "merges_shard_placement_hot_threads": "unverified",
    "recent_causal_changes": "unverified",
    "bulk_deletion_overlap": "unverified",
    "customer_impact": "unverified",
    "recovery": "unverified",
    "counterevidence": "The earlier declining backlog weakens an assumption of sustained deletion pressure; it does not rule out later merge work."
  },
  "access_limitations": [
    "Grafana TLS failure blocks its CloudWatch datasource and production ClickHouse logs.",
    "No native browser or dedicated CloudWatch/OpenSearch connector was available; AWS CLI and Python boto3 were unavailable.",
    "Subagent startup failed before execution."
  ],
  "log_queries_used": [],
  "log_explorer_urls": [],
  "query_status": "No incident-window metrics or log query completed in this pass.",
  "next_step": "Restore Grafana connectivity, then compare incident-window node and fleet metrics with seven days of history and correlate deletion activity with indexing, latency and rejection changes. Capture hot threads if pressure persists; current hot threads cannot prove the historical cause.",
  "production_changes": false,
  "messages_posted": false
}

## Evidence

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.type%3D%22k8s_container%22%0Aresource.labels.container_name%3D%22CRM-conversations%22%0Aseverity%3E%3DERROR;timeRange=2026-12-29T13%3A42%3A32Z%2F2026-12-29T14%3A22%3A32Z?project=highlevel-backend)

### Related incidents
- [Earlier hot-node investigation following fleet replacement — 22 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1797936247861639)
- [Platform confirms audit-log rollout; separate node freeze escalated — 28 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1798451122454679)
- [Nearby indexing-worker CPU alert and bulk-deletion discussion — 29 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1798544117319639)
- [Group-chat inbox fix reported deployed to production — 29 Dec](https://gohighlevel.slack.com/archives/C0CL7RPDKUH/p1798514750037659)
- [URL-deletion worker security fix deployed and sanity checked — 29 Dec](https://gohighlevel.slack.com/archives/C0CL7RPDKUH/p1798529318256089)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 569.7s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 2.0s | ✗ grafana: unknown |
| grafana-worker | worker | 41.3s | ✓ |
| kubectl-worker | worker | 24.5s | ✓ |
| log-explorer-worker | worker | 57.9s | ✓ |
| slack-worker | worker | 101.9s | ✓ |
| triage | worker | 16.6s | ✓ |
| triage_llm_ranking | decision | 29.3s | ✓ |
| deep_dive_pass_1 | worker | 99.8s | ✓ |
| follow_up_check | decision | 12.2s | ✓ |
| deep_dive_pass_2 | worker | 78.2s | ✓ |
| follow_up_check | decision | 11.7s | ✓ |
| deep_dive_pass_3 | worker | 73.6s | ✓ |
| cross_validation | worker | 20.5s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IT5K8EDVAS1ES|#145685 AWS ES Data Node CPU Utilization>* via CRM-conversations runbook: <https://platform.docs/alerts/runbooks/opensearch/alert-response-operational/#cpu|here> AlertValues: Hey, looks like one of the nodes in an AWS ES cluster is having high CPU usage. Please check the details below, Cluster: conversations-search Node: a6Z5yRm6S4qDUxZ6h4R9Og CPU Utilization: 88.31196041604737% Dashboard Link: <https://grafana.platform.prd.msgsndr.net/d/eCN_s8yWk/aws-elasticsearch?orgId=1&amp;viewPanel=66&amp;var-domainName=conversations-search&amp;var-nodeId=a6Z5yRm6S4qDUxZ6h4R9Og> *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IT5K8EDVAS1ES|#145685 AWS ES Data Node CPU Utilization>* via CRM-conversations runbook: <https://platform.docs/alerts/runbooks/opensearch/alert-response-operational/#cpu|here> AlertValues: Hey, looks like one of the nodes in an AWS ES cluster is having high CPU usage. Please check the details below, Cluster: conversations-search Node: a6Z5yRm6S4qDUxZ6h4R9Og CPU Utilization: 88.31196041604737% Dashboard Link: <https://grafana.platform.prd.msgsndr.net/d/eCN_s8yWk/aws-elasticsearch?orgId=1&amp;viewPanel=66&amp;var-domainName=conversations-search&amp;var-nodeId=a6Z5yRm6S4qDUxZ6h4R9Og>
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-29T14:21:53.974Z*