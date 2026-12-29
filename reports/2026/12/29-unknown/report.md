# Alert Investigation: HighCPU

**Investigation ID**: inv-2026-12-29-216eb850
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: conversations-search
**Channel**: slack
**Detected**: 2026-12-29T14:16:00.393Z
**Status**: delivering

## Root Cause

**Summary**: Undetermined. Deletion-driven indexing is plausible, but no two independent sources establish the causal chain from deletion activity to indexing pressure to node CPU elevation. Restore telemetry access and correlate those signals before attributing cause or recommending production mitigation.
**Confidence**: low
**Category**: unknown

## Triage

**Primary Anomaly**: cpu_high
**Details**: Slack reports 87.55% CPU on conversations-search node RkwglMfHTI6DMMGpw1SI-Q at 19:46 IST on 29 Dec; another node reported 88.31% four minutes earlier. CPU duration, baseline, impact and recovery remain unverified because telemetry retrieval failed. CRM-conversations is a team label, not a verified Kubernetes container. No historical RCA is confirmed by current evidence.
**Anomalous**: Yes
**Deep Dive Direction**: YES — the triage direction remains plausible but unverified; current evidence does not point elsewhere. Source code supports deletion → indexing, but does not establish activity during the alert.

Need contemporaneous CPU and peer-node baselines, indexing/search rates, write queues and rejections, deletion backlog and job logs, worker liveness/AckError/redelivery logs, plus deployed subscription and CDC-to-OpenSearch mappings. If indexing pressure does not align, investigate search load, shard imbalance, merges and node health.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Slack | Two nodes reported CPU above 87% four minutes apart. Earlier bulk deletions caused indexing backlog, but no evidence connects that activity to the later node alerts. | ✗ |
| Grafana | TLS failures prevented independent verification of CPU, indexing/search load, baseline, impact and recovery. | ✗ |
| Logs and Kubernetes | No incident logs were retrieved. Histograms targeted an unverified container name; GKE pod checks cannot establish AWS OpenSearch node health. | ✗ |
| Source code | Code supports deletion-to-indexing behavior, but deployed routing and incident-time activity remain unverified. Version conflicts are acknowledged, weakening a conflict-driven retry hypothesis. | ✗ |

### Discrepancies
- Slack establishes the alert time as 19:46 IST, correcting the Grafana finding that no timestamp was supplied.
- The initial payload duplicated one alert; subsequent Slack retrieval identified a distinct second-node alert.
- Empty results and false detection flags represent unavailable evidence, not confirmed health or excluded causes.
- Historical RCA confirmation cannot validate this hypothesis: the stored conclusion explicitly left the CPU trigger unknown.
- Falsification remains incomplete: contemporaneous deletion/indexing activity must align with CPU, and search load, merges or shard imbalance must be evaluated.

## Deep Dive Findings

{
  "status": "inconclusive",
  "root_cause": null,
  "confidence": "low",
  "summary": "Deletion-driven indexing remains plausible, but no incident-time telemetry establishes causation. Grafana TLS failures persist outside the sandbox; CPU duration, impact and recovery remain unknown.",
  "window_utc": {
    "start": "2026-12-29T13:46:00Z",
    "end": "2026-12-29T14:26:00Z"
  },
  "new_findings": [
    {
      "finding": "The earlier log query targeted an outdated worker table.",
      "evidence": "The current GCP skill identifies prod_logs.fluentLogsNewWorkersCluster for worker logs; the previous pass queried prod_logs.fluentLogsWorkersCluster.",
      "limitation": "The previous query failed before retrieval, so this correction provides no incident evidence. Current table contents could not be verified."
    },
    {
      "finding": "The throttled subscription bypasses this worker's per-location rate limiter.",
      "evidence": "apps/conversations/workers/conversations-elastic-indexing-worker.ts:432-476 immediately processes subscriptions containing 'throttled'. The normal path routes configured high-volume locations or events exceeding the configured 4,500-per-minute location threshold to elastic-indexing-conversations-throttled-events.",
      "implication": "The throttled queue name alone does not prove an indexing-rate cap. Other concurrency and deployment controls still require verification.",
      "limitation": "Local source behavior; deployed revision and incident throughput are unknown."
    },
    {
      "finding": "The conversation client resolves its endpoint through ELASTICSEARCH_CRM_CONVERSATIONS_URL.",
      "evidence": "common/clients/elasticsearch/crm.ts:91-96 reads this configuration; production worker YAML references the corresponding secret key for both indexing workers.",
      "limitation": "The deployed endpoint and complete CDC-to-conversations-search mapping remain unverified."
    },
    {
      "finding": "Version conflicts are acknowledged rather than automatically retried.",
      "evidence": "apps/conversations/workers/conversations-elastic-indexing-worker.ts:1020-1042 adds version-conflict messages to successAckIds; other item errors record es_update_failure.",
      "implication": "Version-conflict warnings alone would not establish retry amplification.",
      "limitation": "No contemporaneous AckError, redelivery, liveness or indexing-error logs were retrieved."
    },
    {
      "finding": "Historical confirmation does not supply a confirmed causal explanation.",
      "evidence": "Read-only SQLite lookup found inv-2026-12-21-9cb3dc5d marked rca_confirmed=1, but its stored conclusion explicitly says the CPU trigger was unknown.",
      "limitation": "This cannot validate deletion pressure, merges or another cause for the current alert."
    }
  ],
  "access_checks": [
    {
      "path": "Existing Grafana CLI using saved browser-session authentication",
      "result": "/api/org failed before TLS establishment; authentication validity remains unknown."
    },
    {
      "path": "Unauthenticated connectivity check against grafana.platform.prd.msgsndr.net, including outside the sandbox",
      "result": "Both attempts returned curl error 35. This is not resolved by sandbox escalation."
    },
    {
      "path": "Native telemetry connectors and AWS CLI",
      "result": "No suitable telemetry connector or installed AWS CLI was found."
    }
  ],
  "log_queries_used": [],
  "log_query_status": "No new log query executed because Grafana session validation failed.",
  "log_explorer_urls": [],
  "unresolved": [
    "Both nodes' CPU duration, peer-node comparison and historical baselines.",
    "Indexing versus search rates, write queues, rejections, merges and shard imbalance.",
    "Incident-time deletion backlog, job activity and worker retry signals.",
    "Deployed subscriptions, CDC routing, revision and OpenSearch endpoint.",
    "Customer impact and sustained recovery."
  ],
  "next_action": "Restore Grafana connectivity, then correlate node CPU with indexing/search and merge metrics, PubSub backlog and retries, and deletion-job logs from the current worker table. Source code alone does not justify production mitigation.",
  "changes_made": false
}

## Evidence

### Related incidents
- [Second node CPU alert four minutes earlier — 29 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1798553552418399)
- [Bulk contact deletions and indexing-worker CPU warning — 29 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1798544117319639)
- [Platform explains fleet replacement and separate node-freeze escalation — 28 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1798451122454679)
- [Group-chat inbox fix reported deployed — 29 Dec](https://gohighlevel.slack.com/archives/C0CL7RPDKUH/p1798514750037659)
- [URL-deletion worker fix reported deployed and checked — 29 Dec](https://gohighlevel.slack.com/archives/C0CL7RPDKUH/p1798529318256089)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 723.1s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 1.7s | ✗ grafana: unknown |
| grafana-worker | worker | 47.8s | ✓ |
| kubectl-worker | worker | 29.9s | ✓ |
| log-explorer-worker | worker | 78.7s | ✓ |
| slack-worker | worker | 143.2s | ✓ |
| triage | worker | 16.4s | ✓ |
| triage_llm_ranking | decision | 31.8s | ✓ |
| deep_dive_pass_1 | worker | 86.3s | ✓ |
| follow_up_check | decision | 12.7s | ✓ |
| deep_dive_pass_2 | worker | 148.5s | ✓ |
| follow_up_check | decision | 12.9s | ✓ |
| deep_dive_pass_3 | worker | 93.9s | ✓ |
| cross_validation | worker | 19.3s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I67RZBBQ68WCL|#145686 AWS ES Data Node CPU Utilization>* via CRM-conversations runbook: <https://platform.docs/alerts/runbooks/opensearch/alert-response-operational/#cpu|here> AlertValues: Hey, looks like one of the nodes in an AWS ES cluster is having high CPU usage. Please check the details below, Cluster: conversations-search Node: RkwglMfHTI6DMMGpw1SI-Q CPU Utilization: 87.54878436864594% Dashboard Link: <https://grafana.platform.prd.msgsndr.net/d/eCN_s8yWk/aws-elasticsearch?orgId=1&amp;viewPanel=66&amp;var-domainName=conversations-search&amp;var-nodeId=RkwglMfHTI6DMMGpw1SI-Q> *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I67RZBBQ68WCL|#145686 AWS ES Data Node CPU Utilization>* via CRM-conversations runbook: <https://platform.docs/alerts/runbooks/opensearch/alert-response-operational/#cpu|here> AlertValues: Hey, looks like one of the nodes in an AWS ES cluster is having high CPU usage. Please check the details below, Cluster: conversations-search Node: RkwglMfHTI6DMMGpw1SI-Q CPU Utilization: 87.54878436864594% Dashboard Link: <https://grafana.platform.prd.msgsndr.net/d/eCN_s8yWk/aws-elasticsearch?orgId=1&amp;viewPanel=66&amp;var-domainName=conversations-search&amp;var-nodeId=RkwglMfHTI6DMMGpw1SI-Q>
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-29T14:37:10.086Z*