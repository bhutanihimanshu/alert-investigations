# Alert Investigation: HighCPU

**Investigation ID**: inv-2026-12-21-9cb3dc5d
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: conversations-search
**Channel**: slack
**Detected**: 2026-12-21T18:44:32.854Z
**Status**: delivering

## Root Cause

**Summary**: Elevated CPU on conversations-search node mc8Tm-nGQ4mgwva9zTe69A is supported by CloudWatch metrics. The trigger remains unknown; indexing pressure, search load, shard imbalance, merges and retry amplification are unverified hypotheses. CPU subsequently declined, but sustained recovery is unconfirmed.
**Confidence**: low
**Category**: undetermined

## Triage

**Primary Anomaly**: cpu_high
**Details**: AWS OpenSearch conversations-search node mc8Tm-nGQ4mgwva9zTe69A had the highest incident mean CPU among 33 returned nodes: 72.45%, peaking at 79.24%. Last returned CPU was 69.17%; current recovery is unverified. No substantial HTTP 5xx spike was observed. Historical indexing-load RCAs are plausible hypotheses, but current indexing/search baselines, CPU correlation, worker errors and deployment attribution are missing. Empty logs for CRM-conversations reflect an unconfirmed container mapping, not evidence of healthy applications.
**Anomalous**: Yes
**Deep Dive Direction**: YES — the triage direction remains correct: CPU pressure coincided with increased indexing and search load, but neither is established as the cause. Indexer contention remains unproven as a contributor.

Need shard distribution, merge/refresh activity, hot threads, traffic-source attribution, production endpoint/deployed revision, subscriber failure/redelivery metrics, and current CPU data to verify recovery.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Grafana / CloudWatch | Confirms elevated node CPU: incident mean 72.45%, peak 79.24%. Does not establish the cause. | ✓ |
| Deep dive | CPU declined to 61.57% at 00:24 IST. This uses the same CloudWatch source, so it is not independent corroboration or proof of sustained recovery. | ✓ |
| Slack | Repeats the CPU alert without human diagnosis or resolution; provides no independent causal evidence. | ✓ |
| Application logs and Kubernetes | Application mapping and log coverage were unverified; Kubernetes checks were not applicable to the identified AWS node. These results neither confirm nor disprove a cause. | ✗ |
| Local source code | Identifies an Elasticsearch configuration path, but the deployed revision and production endpoint were not verified. Connection to the affected domain remains unproven. | ✗ |

### Discrepancies
- Triage describes increased indexing/search load, but supplied metrics lack valid baselines establishing an increase or temporal CPU correlation.
- Empty logs cannot establish healthy workers, absent contention, or absence of an infrastructure event.
- No substantial HTTP 5xx spike was observed; latency, rejection rates and customer impact remain unverified.
- Falsification remains incomplete: verify the worker targets this domain, then compare CPU against indexing/search, retries and shard activity during incident and normal periods.
- No proposed causal mechanism has support from two independent sources.

## Deep Dive Findings

{
  "status": "partial",
  "root_cause": null,
  "confidence": "low",
  "findings": [
    {
      "finding": "Fresh CPU data shows improvement, but sustained recovery remains unverified.",
      "node": "mc8Tm-nGQ4mgwva9zTe69A",
      "samples_ist": [
        {"time": "2026-12-22 00:16", "cpu_percent": 77.28},
        {"time": "2026-12-22 00:21", "cpu_percent": 70.93},
        {"time": "2026-12-22 00:24", "cpu_percent": 61.57}
      ],
      "source": "Live Grafana CloudWatch query; AWS/ES CPUUtilization, Average, 60-second period."
    },
    {
      "finding": "Local source identifies the conversation Elasticsearch configuration path.",
      "worker": "conversations-elastic-indexing-worker",
      "client_file": "common/clients/elasticsearch/crm.ts",
      "configuration": "conversationsESClient resolves ELASTICSEARCH_CRM_CONVERSATIONS_URL with config.elasticSearchClusters.conversation.host.",
      "limitation": "The production endpoint value and deployed revision were not verified; this does not establish connection to the alerting domain."
    },
    {
      "finding": "The corrected ClickHouse query returned zero rows for both candidate indexer deployments.",
      "limitation": "Cluster/table coverage remains unverified. Empty results do not establish healthy workers or absence of contention."
    }
  ],
  "interpretation": "Prior indexing/search increases remain correlations. This pass does not establish shard imbalance, merge pressure, retry amplification, or a deployment as the trigger.",
  "remaining_checks": [
    "Authenticated domain access for shard distribution, merge/refresh statistics and hot threads.",
    "Live endpoint mapping and deployed revision.",
    "Correct per-cluster worker logs and subscriber failure/redelivery metrics.",
    "Request-source attribution and sustained CPU recovery."
  ],
  "access": "Existing Grafana CLI session validated through /api/org; reused authenticated CloudWatch POST access. AWS CLI unavailable. No production changes or messages posted.",
  "log_queries_used": [
    "SELECT deployment_name, log_level, label_commit_id, count() AS n FROM prod_logs.fluentLogsAllClusters WHERE timestamp >= toDateTime('2026-12-21 18:30:00') AND timestamp < toDateTime('2026-12-21 18:56:00') AND deployment_name IN ('conversations-elastic-indexing-worker','conversations-elastic-indexing-throttled-worker') GROUP BY deployment_name, log_level, label_commit_id ORDER BY n DESC"
  ],
  "log_explorer_urls": [],
  "dashboard_url": "https://grafana.platform.prd.msgsndr.net/d/eCN_s8yWk?orgId=1&var-datasource=4PeY_YyVz&var-region=default&var-clientId=696084496265&var-domainName=conversations-search&var-nodeId=mc8Tm-nGQ4mgwva9zTe69A&from=1797877800000&to=1797879360000",
  "next_action": "Resolve authenticated production OpenSearch access and the worker's per-cluster log table before attributing CPU pressure or recommending capacity changes."
}

## Evidence

### Dashboards (incident window)
- [CPU — conversations-search: affected node peaks at 79.24%](https://grafana.platform.prd.msgsndr.net/d/eCN_s8yWk?orgId=1&var-datasource=4PeY_YyVz&var-region=default&var-clientId=696084496265&var-domainName=conversations-search&var-nodeId=mc8Tm-nGQ4mgwva9zTe69A&viewPanel=66&from=1797876872854&to=1797880472854)
- [JVM memory — conversations-search: affected node peaks at 67.2%](https://grafana.platform.prd.msgsndr.net/d/eCN_s8yWk?orgId=1&var-datasource=4PeY_YyVz&var-region=default&var-clientId=696084496265&var-domainName=conversations-search&var-nodeId=mc8Tm-nGQ4mgwva9zTe69A&viewPanel=70&from=1797876872854&to=1797880472854)
- [Grafana dashboard](https://grafana.platform.prd.msgsndr.net/d/eCN_s8yWk?orgId=1&var-datasource=4PeY_YyVz&var-region=default&var-clientId=696084496265&var-domainName=conversations-search&var-nodeId=mc8Tm-nGQ4mgwva9zTe69A&from=1797877800000&to=1797879360000)

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.type%3D%22k8s_container%22%0Aresource.labels.container_name%3D%22CRM-conversations%22%0Aseverity%3E%3DERROR;timeRange=2026-12-21T18%3A14%3A32Z%2F2026-12-21T19%3A14%3A32Z?project=highlevel-backend)

### Related incidents
- [Same cluster storage warning; reported resolved — 20 Dec](https://gohighlevel.slack.com/archives/C037P99NQGP/p1797756391468639)
- [Custom-provider worker deployment and successful production sanity — 21 Dec](https://gohighlevel.slack.com/archives/C0CL7RPDKUH/p1797842771168049)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 724.9s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 4.4s | ✓ |
| grafana-worker | worker | 122.1s | ✓ |
| kubectl-worker | worker | 27.3s | ✓ |
| log-explorer-worker | worker | 69.6s | ✓ |
| slack-worker | worker | 97.7s | ✓ |
| triage | worker | 17.6s | ✓ |
| triage_llm_ranking | decision | 27.8s | ✓ |
| deep_dive_pass_1 | worker | 129.6s | ✓ |
| follow_up_check | decision | 10.5s | ✓ |
| deep_dive_pass_2 | worker | 87.4s | ✓ |
| follow_up_check | decision | 10.0s | ✓ |
| deep_dive_pass_3 | worker | 101.7s | ✓ |
| cross_validation | worker | 19.4s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/INRKQ64UTPC6R|#144183 AWS ES Data Node CPU Utilization>* via CRM-conversations runbook: <https://platform.docs/alerts/runbooks/opensearch/alert-response-operational/#cpu|here> AlertValues: Hey, looks like one of the nodes in an AWS ES cluster is having high CPU usage. Please check the details below, Cluster: conversations-search Node: mc8Tm-nGQ4mgwva9zTe69A CPU Utilization: 72.06046298008567% Dashboard Link: <https://grafana.platform.prd.msgsndr.net/d/eCN_s8yWk/aws-elasticsearch?orgId=1&amp;viewPanel=66&amp;var-domainName=conversations-search&amp;var-nodeId=mc8Tm-nGQ4mgwva9zTe69A> *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/INRKQ64UTPC6R|#144183 AWS ES Data Node CPU Utilization>* via CRM-conversations runbook: <https://platform.docs/alerts/runbooks/opensearch/alert-response-operational/#cpu|here> AlertValues: Hey, looks like one of the nodes in an AWS ES cluster is having high CPU usage. Please check the details below, Cluster: conversations-search Node: mc8Tm-nGQ4mgwva9zTe69A CPU Utilization: 72.06046298008567% Dashboard Link: <https://grafana.platform.prd.msgsndr.net/d/eCN_s8yWk/aws-elasticsearch?orgId=1&amp;viewPanel=66&amp;var-domainName=conversations-search&amp;var-nodeId=mc8Tm-nGQ4mgwva9zTe69A>
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-21T18:56:55.682Z*