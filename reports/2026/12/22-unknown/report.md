# Alert Investigation: HighCPU

**Investigation ID**: inv-2026-12-21-5fe06463
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: conversations-search
**Channel**: slack
**Detected**: 2026-12-21T18:59:05.852Z
**Status**: delivering

## Root Cause

**Summary**: CPU pressure was concentrated on two conversations-search nodes. Disproportionate node-local processing cost is plausible, but merges, refreshes, expensive writes and indexing amplification remain hypotheses. Validate incident-window shard placement and merge/refresh telemetry against indexing latency and backfill records; current hot threads cannot reconstruct the historical cause.
**Confidence**: low
**Category**: undetermined

## Triage

**Primary Anomaly**: cpu_high
**Details**: conversations-search node ObAstmctRrybJV7TubslfA averaged 56.46% CPU in the latest hour versus a 51.69% baseline p95 across only 35 preceding hourly samples; the alert reported 71.51%. Another domain node alerted 14m33s earlier. JVM pressure, search/indexing rates and domain 5xx remain within observed hourly ranges. Historical indexing amplification, backfill and query-efficiency RCAs are plausible leads, not confirmed matches; current worker logs and peer-node metrics are missing.
**Anomalous**: Yes
**Deep Dive Direction**: YES — The node-local processing/merge investigation remains appropriate; indexing amplification is unconfirmed. Declining lock warnings weaken a contention-surge explanation.

Need authenticated conversations-search diagnostics for both nodes: historical per-shard merge/refresh metrics, shard placement, peer-node CPU, and verified backfill activity. Contemporaneous hot-thread/task captures would help; current captures cannot reconstruct the alert window.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Grafana / CloudWatch | Target-node CPU averaged 56.46% versus a 51.69% baseline p95. Hourly JVM pressure, traffic and domain 5xx remained within observed ranges. Confirms elevated CPU, not its cause. | ✓ |
| Recovered peer-node metrics | During 00:15–00:30 IST, target and peer CPU averaged 73.48% and 69.65%, versus 41.12% across the other 31 nodes. Supports uneven processing cost; recovered worker output is not an independent verification. | ✓ |
| Slack | Two same-domain nodes alerted 14m33s apart. Threads contain no confirmed diagnosis. Alert notifications may repeat the metric source and do not independently establish causation. | ✓ |
| Scoped worker logs | No conversations-named backfill deployment appeared in the queried cluster. This neither establishes indexing amplification nor excludes differently named or external backfills. | ✗ |
| Kubernetes / Cloud Monitoring logs | No valid Kubernetes workload was identified. Missing time series for CRM-conversations are unavailable evidence, not proof of healthy logs. | ✗ |

### Discrepancies
- No proposed causal mechanism is supported by two independent sources; CPU elevation is established, but trigger and customer impact remain unverified.
- Falsification check: target-node indexing latency rose while indexing and search rates declined, weakening a concurrent traffic-surge explanation. Declining lock warnings also weaken a contention-surge explanation.
- The node baseline contains only 35 preceding hourly samples. Hourly averages cannot exclude short spikes or be directly equated with the alert value.
- Grafana's initial missing-timestamp limitation is resolved by Slack: the alert occurred on 22 Dec 2026 at 00:29:05 IST. Peer comparison windows overlap this time.
- Historical shard placement, merge/refresh activity and backfill execution remain unavailable. Same-day deployments do not establish a change within the preceding two hours or a causal link.

## Deep Dive Findings

{
  "status": "partial",
  "conclusion": "Recovered peer-node evidence supports disproportionate node-local processing cost, but merges, refreshes, expensive writes and indexing amplification remain unconfirmed.",
  "confidence": "Low for root cause.",
  "findings": [
    {
      "finding": "Peer-node metrics were already captured in this investigation's debug.json.",
      "provenance": "Prior worker output recovered this pass; metrics not independently re-queried.",
      "comparison_windows_ist": ["2026-12-22 00:00–00:15", "2026-12-22 00:15–00:30"],
      "cpu_percent": {
        "ObAstmctRrybJV7TubslfA": [46.44, 73.48],
        "mc8Tm-nGQ4mgwva9zTe69A": [73.11, 69.65],
        "other_31_nodes_median": [43.32, 41.12]
      },
      "interpretation": "Both nodes were disproportionately busy. The first node's indexing latency increased while its indexing and search rates declined, weakening a concurrent traffic-surge explanation."
    },
    {
      "finding": "No conversations-named backfill deployment appeared in the scoped worker-log query.",
      "observed_backfill_deployments": {
        "leadgen-ad-publishing-sync-backfill-worker": 7158,
        "automation-events-management-portal-backfill-worker": 311
      },
      "limitation": "Counts are log entries, not processed records. This does not exclude backfill under another deployment name, in another cluster, or through an external job."
    },
    {
      "finding": "Grafana authentication succeeded and the dedicated OpenSearch CPU dashboard was accessible.",
      "access_path": "Existing authenticated Grafana session CLI.",
      "limitation": "No authenticated conversations-search diagnostic connection or historical shard-level merge/refresh evidence was established. The remembered direct-access reference file was missing."
    }
  ],
  "log_queries_used": [
    {
      "sql": "SELECT deployment_name, count() n, min(timestamp) first_seen, max(timestamp) last_seen FROM prod_logs.fluentLogsNewWorkersCluster WHERE timestamp >= '2026-12-21 18:00:00' AND timestamp < '2026-12-21 19:15:00' AND deployment_name LIKE '%backfill%' GROUP BY deployment_name ORDER BY n DESC LIMIT 15",
      "result": "Two deployment groups returned."
    }
  ],
  "source_urls": [
    "https://grafana.platform.prd.msgsndr.net/d/aws-es-high-cpu-node/aws-opensearch-high-cpu-node-investigation?var-datasource=4PeY_YyVz&var-region=default&var-clientId=696084496265&var-domainName=conversations-search&var-nodeId=ObAstmctRrybJV7TubslfA&var-nodeId=mc8Tm-nGQ4mgwva9zTe69A&from=1797876000000&to=1797879600000"
  ],
  "log_explorer_urls": [],
  "next_action": "Retrieve incident-window shard placement and merge/refresh telemetry from retained OpenSearch monitoring, plus backfill execution records. Current hot threads or tasks cannot establish the historical cause."
}

## Evidence

### Dashboards (incident window)
- [CPU — conversations-search alert node, elevated latest hourly average](https://grafana.platform.prd.msgsndr.net/d/eCN_s8yWk/aws-elasticsearch?orgId=1&var-datasource=4PeY_YyVz&var-region=default&var-clientId=696084496265&var-domainName=conversations-search&var-nodeId=ObAstmctRrybJV7TubslfA&from=1797876220600&to=1797879820600&viewPanel=66)

### Related incidents
- [Another node in the same cluster exceeded 72% CPU — 22 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1797878672854529)
- [Message-search fix deployed; production sanity passed — 21 Dec](https://gohighlevel.slack.com/archives/C0CL7RPDKUH/p1797840412041759)
- [Instagram media support deployed to conversations servers and worker — 21 Dec](https://gohighlevel.slack.com/archives/C0CL7RPDKUH/p1797833335003099)
- [Custom-provider header deployment; production sanity passed — 21 Dec](https://gohighlevel.slack.com/archives/C0CL7RPDKUH/p1797842771168049)
- [Same-cluster storage warning reported resolved — 20 Dec](https://gohighlevel.slack.com/archives/C037P99NQGP/p1797756391468639)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 879.4s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 2.5s | ✓ |
| grafana-worker | worker | 130.8s | ✓ |
| kubectl-worker | worker | 19.1s | ✓ |
| log-explorer-worker | worker | 40.3s | ✓ |
| slack-worker | worker | 93.8s | ✓ |
| triage | worker | 17.4s | ✓ |
| triage_llm_ranking | decision | 27.7s | ✓ |
| deep_dive_pass_1 | worker | 124.6s | ✓ |
| follow_up_check | decision | 10.7s | ✓ |
| deep_dive_pass_2 | worker | 299.5s | ✓ |
| follow_up_check | decision | 13.7s | ✓ |
| deep_dive_pass_3 | worker | 72.6s | ✓ |
| cross_validation | worker | 26.6s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IJNJT5QHVVWSV|#144184 AWS ES Data Node CPU Utilization>* via CRM-conversations runbook: <https://platform.docs/alerts/runbooks/opensearch/alert-response-operational/#cpu|here> AlertValues: Hey, looks like one of the nodes in an AWS ES cluster is having high CPU usage. Please check the details below, Cluster: conversations-search Node: ObAstmctRrybJV7TubslfA CPU Utilization: 71.50573611504441% Dashboard Link: <https://grafana.platform.prd.msgsndr.net/d/eCN_s8yWk/aws-elasticsearch?orgId=1&amp;viewPanel=66&amp;var-domainName=conversations-search&amp;var-nodeId=ObAstmctRrybJV7TubslfA> *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IJNJT5QHVVWSV|#144184 AWS ES Data Node CPU Utilization>* via CRM-conversations runbook: <https://platform.docs/alerts/runbooks/opensearch/alert-response-operational/#cpu|here> AlertValues: Hey, looks like one of the nodes in an AWS ES cluster is having high CPU usage. Please check the details below, Cluster: conversations-search Node: ObAstmctRrybJV7TubslfA CPU Utilization: 71.50573611504441% Dashboard Link: <https://grafana.platform.prd.msgsndr.net/d/eCN_s8yWk/aws-elasticsearch?orgId=1&amp;viewPanel=66&amp;var-domainName=conversations-search&amp;var-nodeId=ObAstmctRrybJV7TubslfA>
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-21T19:14:55.631Z*