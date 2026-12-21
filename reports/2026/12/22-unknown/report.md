# Alert Investigation: HighCPU

**Investigation ID**: inv-2026-12-21-a729e601
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: conversations-search
**Channel**: slack
**Detected**: 2026-12-21T20:21:33.631Z
**Status**: delivering

## Root Cause

**Summary**: CPU elevation is supported for OpenSearch domain conversations-search, node PqcaSsk7RQKiYWYbTHdN-g, through 02:02 IST on 22 December 2026. The causal chain remains unverified; neither segment merges nor Redis contention is established. Sustained recovery is unconfirmed.
**Confidence**: low
**Category**: unknown

## Triage

**Primary Anomaly**: cpu_high
**Details**: OpenSearch conversations-search node PqcaSsk7RQKiYWYbTHdN-g peaked at 85.96% CPU and remained at 70.36%; JVM pressure was 38.2% and domain 5xx were not elevated. Two other nodes alerted earlier, but their recovery does not establish this node's recovery. Root cause and current rejection rates remain unverified; application-log queries used a routing label rather than a valid container.
**Anomalous**: Yes
**Deep Dive Direction**: YES — The triage direction remains correct: investigate node-local expensive operations and background work. Neither segment merges nor Redis contention is proven causal; recovery remains unconfirmed.

Need authenticated shard/merge statistics and hot threads, node replacement/change history, deployed writer endpoint mappings, matched-baseline write amplification/retries, and affected-node CPU/rejection monitoring beyond 02:00 IST.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Grafana/CloudWatch | Affected-node CPU peaked at 85.96% and remained 69.21–80.01% at 02:00–02:02 IST. Three samples showed zero search/write rejections and queues; sustained recovery and customer impact remain unverified. | ✓ |
| Deep dive | Confirms continued CPU elevation but reuses CloudWatch telemetry; it is not independent causal corroboration. No hot-thread, shard or merge evidence identifies the CPU-consuming operation. | ✓ |
| Slack | Confirms the affected-node alert at 01:51:33 IST, without diagnosis or resolution. Recovery and suggested segment merges concern different nodes and do not establish this node's cause. | ✓ |
| Application logs and Kubernetes | Provide no usable causal evidence: CRM-conversations was a routing label, not a verified container. Empty log results do not demonstrate application health; Kubernetes checks were unavailable. | ✗ |

### Discrepancies
- No proposed root cause has support from two independent sources; repeated CloudWatch queries and metric-derived alerts cannot satisfy that requirement.
- The Grafana pass lacked the alert timestamp, subsequently established by Slack. Minute observations and incomplete hourly baselines are not directly comparable.
- Low domain 5xx and three zero-rejection samples do not exclude latency degradation or impact outside those samples.
- Segment merges, Redis contention, traffic growth and infrastructure turnover remain hypotheses. Falsification requires operation-level CPU evidence, verified dependency/endpoint mappings and matched-resolution timing against a baseline.
- Listed deployment messages do not establish a change within two hours before the alert or a causal connection.

## Deep Dive Findings

{
  "status": "partial",
  "root_cause": "Unconfirmed. Neither segment merges nor Redis contention is established as causal.",
  "confidence": "Medium for observed metrics; low for causation.",
  "findings": [
    {
      "finding": "Affected-node CPU remained elevated beyond 02:00 IST; sustained recovery is not established.",
      "node": "PqcaSsk7RQKiYWYbTHdN-g",
      "cpu_percent": {
        "2026-12-22T02:00:00+05:30": 80.01,
        "2026-12-22T02:01:00+05:30": 77.39,
        "2026-12-22T02:02:00+05:30": 69.21
      }
    },
    {
      "finding": "Search/write rejection and queue metrics were zero in all three returned one-minute samples.",
      "window_ist": "2026-12-22 02:00–02:02",
      "limitation": "These samples do not establish absence of customer impact."
    },
    {
      "finding": "JVM pressure declined from 63.9% to 37.4% to 7.4% across the same samples.",
      "interpretation": "This does not identify the CPU-consuming operation or prove a restart or garbage-collection cause."
    }
  ],
  "access": "Existing Grafana CLI session validated through /api/org; CloudWatch metrics queried through authenticated Grafana /api/ds/query.",
  "metric_queries_used": {
    "namespace": "AWS/ES",
    "dimensions": {
      "ClientId": "696084496265",
      "DomainName": "conversations-search",
      "NodeId": "PqcaSsk7RQKiYWYbTHdN-g"
    },
    "metrics": [
      "CPUUtilization",
      "JVMMemoryPressure",
      "ThreadpoolSearchRejected",
      "ThreadpoolWriteRejected",
      "ThreadpoolSearchQueue",
      "ThreadpoolWriteQueue"
    ],
    "statistic": "Average",
    "period_seconds": 60
  },
  "log_queries_used": [],
  "log_explorer_urls": [],
  "sources": [
    {
      "name": "Affected-node metrics",
      "url": "https://grafana.platform.prd.msgsndr.net/d/eCN_s8yWk?orgId=1&var-datasource=4PeY_YyVz&var-region=default&var-clientId=696084496265&var-domainName=conversations-search&var-nodeId=PqcaSsk7RQKiYWYbTHdN-g&from=1797885000000&to=1797885180000"
    }
  ],
  "remaining_checks": [
    "Authenticated OpenSearch shard/merge statistics and hot threads remain unavailable.",
    "Node replacement and domain change history remain unverified; AWS CLI is unavailable.",
    "Deployed writer endpoints and matched-baseline write amplification/retries remain unverified.",
    "Continue affected-node monitoring to establish sustained recovery."
  ],
  "limitations": [
    "Native browser access was unavailable; parallel delegation failed to load its context.",
    "This pass extends metrics only through 02:02 IST and does not resolve the causal evidence gaps."
  ]
}

## Evidence

### Dashboards (incident window)
- [CPU — conversations-search affected node: elevated CPU and recent spike](https://grafana.platform.prd.msgsndr.net/d/eCN_s8yWk?orgId=1&var-datasource=4PeY_YyVz&var-region=default&var-clientId=696084496265&var-domainName=conversations-search&var-nodeId=PqcaSsk7RQKiYWYbTHdN-g&from=1797881220000&to=1797884820000&viewPanel=66)
- [JVM pressure — conversations-search affected node: latest 38.2%](https://grafana.platform.prd.msgsndr.net/d/eCN_s8yWk?orgId=1&var-datasource=4PeY_YyVz&var-region=default&var-clientId=696084496265&var-domainName=conversations-search&var-nodeId=PqcaSsk7RQKiYWYbTHdN-g&from=1797881220000&to=1797884820000&viewPanel=70)
- [HTTP responses — conversations-search: elevated volume without elevated 5xx](https://grafana.platform.prd.msgsndr.net/d/eCN_s8yWk?orgId=1&var-datasource=4PeY_YyVz&var-region=default&var-clientId=696084496265&var-domainName=conversations-search&var-nodeId=PqcaSsk7RQKiYWYbTHdN-g&from=1797881220000&to=1797884820000&viewPanel=34)
- [Affected-node metrics](https://grafana.platform.prd.msgsndr.net/d/eCN_s8yWk?orgId=1&var-datasource=4PeY_YyVz&var-region=default&var-clientId=696084496265&var-domainName=conversations-search&var-nodeId=PqcaSsk7RQKiYWYbTHdN-g&from=1797885000000&to=1797885180000)

### Related incidents
- [Another cluster node exceeded 72% CPU — 22 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1797878672854529)
- [Second node CPU spike; team reported recovery — 22 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1797879545852039)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 654.6s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 3.5s | ✓ |
| grafana-worker | worker | 101.3s | ✓ |
| kubectl-worker | worker | 15.2s | ✓ |
| log-explorer-worker | worker | 104.4s | ✓ |
| slack-worker | worker | 57.7s | ✓ |
| triage | worker | 15.8s | ✓ |
| triage_llm_ranking | decision | 27.9s | ✓ |
| deep_dive_pass_1 | worker | 115.4s | ✓ |
| follow_up_check | decision | 12.6s | ✓ |
| deep_dive_pass_2 | worker | 96.7s | ✓ |
| follow_up_check | decision | 10.9s | ✓ |
| deep_dive_pass_3 | worker | 73.2s | ✓ |
| cross_validation | worker | 20.1s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I6N23RF9ZDH9K|#144196 AWS ES Data Node CPU Utilization>* via CRM-conversations runbook: <https://platform.docs/alerts/runbooks/opensearch/alert-response-operational/#cpu|here> AlertValues: Hey, looks like one of the nodes in an AWS ES cluster is having high CPU usage. Please check the details below, Cluster: conversations-search Node: PqcaSsk7RQKiYWYbTHdN-g CPU Utilization: 71.4825986338599% Dashboard Link: <https://grafana.platform.prd.msgsndr.net/d/eCN_s8yWk/aws-elasticsearch?orgId=1&amp;viewPanel=66&amp;var-domainName=conversations-search&amp;var-nodeId=PqcaSsk7RQKiYWYbTHdN-g> *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I6N23RF9ZDH9K|#144196 AWS ES Data Node CPU Utilization>* via CRM-conversations runbook: <https://platform.docs/alerts/runbooks/opensearch/alert-response-operational/#cpu|here> AlertValues: Hey, looks like one of the nodes in an AWS ES cluster is having high CPU usage. Please check the details below, Cluster: conversations-search Node: PqcaSsk7RQKiYWYbTHdN-g CPU Utilization: 71.4825986338599% Dashboard Link: <https://grafana.platform.prd.msgsndr.net/d/eCN_s8yWk/aws-elasticsearch?orgId=1&amp;viewPanel=66&amp;var-domainName=conversations-search&amp;var-nodeId=PqcaSsk7RQKiYWYbTHdN-g>
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-21T20:34:34.083Z*