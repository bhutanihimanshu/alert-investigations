# Alert Investigation: AWSOpenSearchDataNodeCPU

**Investigation ID**: inv-2026-12-30-d27e3a4d
**Workload**: conversations-search
**Container**: conversations-search
**Cluster**: conversations-search
**Channel**: slack
**Detected**: 2026-12-30T16:13:00.669Z
**Status**: delivering

## Root Cause

**Summary**: Alert 145854 reports high CPU for DomainName=conversations-search, NodeId=TN7asuUvQRS-yG5NCrqnhA at 2026-12-30T16:13:00.669Z. Available evidence establishes neither a causal chain nor sustained pressure, impact or recovery. Request load and background work remain untested hypotheses.
**Confidence**: low
**Category**: undetermined

## Triage

**Primary Anomaly**: cpu_high
**Details**: Alert 145854 reports CPU utilization of 80.43721843070514% for DomainName=conversations-search, NodeId=TN7asuUvQRS-yG5NCrqnhA. isAnomalous reflects the reported high-CPU alert; baseline deviation, duration, impact and recovery remain unverified. Grafana returned HTTP 401, and Slack contains no diagnosis.
**Anomalous**: Yes
**Deep Dive Direction**: YES — The high-CPU triage direction remains correct; no evidence points elsewhere. Root cause is undetermined.

Need validated read-only Grafana access and query dimensions, incident-versus-baseline and peer-node metrics for CPU, search/indexing load, latency, JVM pressure, rejections and segments, plus evidence of impact or recovery. Do not refresh access or infer query targets.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Grafana layer | Saved-session access returned HTTP 401; no metrics were queried. CPU duration, baseline, impact and causal mechanism remain unverified. | ✓ |
| Slack layer | The source thread repeats the reported CPU value of 80.43721843070514% but contains no diagnosis or recovery evidence. It is not independent corroboration of the originating alert. | ✓ |
| Deep dive | Root cause remains undetermined. This assessment reuses supplied findings without new reads and therefore adds no independent evidence. | ✓ |

### Discrepancies
- No substantive contradictions exist, but agreement reflects shared missing evidence rather than independent causal validation.
- No causal finding meets the requirement for two independent supporting sources.
- Falsification remains blocked: request-load attribution requires incident-aligned load and CPU comparisons against baseline and peer nodes. Validated metrics showing no corresponding load increase would weaken that hypothesis; those metrics are unavailable.
- Slack search absence does not disprove related incidents or potential causes.

## Deep Dive Findings

{
  "findings": {
    "alert_id": 145854,
    "DomainName": "conversations-search",
    "NodeId": "TN7asuUvQRS-yG5NCrqnhA",
    "alert_time": "2026-12-30T16:13:00.669Z",
    "status": "blocked",
    "reported_cpu_percent": 80.43721843070514,
    "cause_assessment": "No specific cause was proposed to disprove. Request load and background work remain untested possibilities; available evidence supports neither.",
    "evidence": [
      "The supplied Slack findings describe the alert and one automated invitation, without diagnosis, mitigation, impact assessment or recovery confirmation.",
      "The reported CPU value does not establish sustained pressure, baseline deviation, current CPU or recovery."
    ],
    "root_cause": "Undetermined",
    "impact": "Unverified",
    "recovery": "Unverified",
    "confidence": "Low for cause and impact",
    "independent_corroboration": false,
    "evidence_provenance": "Supplied findings only; no new reads, access refresh or metric queries performed."
  },
  "blockers": [
    "Prior Grafana validation returned HTTP 401; access refresh is prohibited.",
    "Dashboard datasource, region, ClientId and target dimensions remain unvalidated.",
    "Incident-versus-baseline and same-domain peer comparisons are unavailable for CPUUtilization, SearchRate, IndexingRate, SearchLatency, JVMMemoryPressure, rejections and segments.",
    "Prior Slack searches found no matches; search absence does not disprove related incidents or establish a cause.",
    "Metrics alone cannot identify a specific hot thread."
  ],
  "supporting_dashboard_urls": [],
  "supporting_thread_urls": [
    "https://gohighlevel.enterprise.slack.com/archives/C097UPY34QJ/p1798647180669629"
  ],
  "log_queries": [],
  "log_explorer_urls": []
}

## Evidence

### Dashboards (incident window)
- [Aws Elasticsearch — panel 66](https://grafana.platform.prd.msgsndr.net/d/eCN_s8yWk/aws-elasticsearch?orgId=1&viewPanel=66&var-domainName=conversations-search&var-nodeId=TN7asuUvQRS-yG5NCrqnhA)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 11

**Total worker time**: 350.2s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 123.6s | ✗ grafana: expired |
| grafana-worker | worker | 45.8s | ✓ |
| slack-worker | worker | 52.4s | ✓ |
| triage | worker | 17.9s | ✓ |
| triage_llm_ranking | decision | 12.3s | ✓ |
| deep_dive_pass_1 | worker | 18.5s | ✓ |
| follow_up_check | decision | 11.7s | ✓ |
| deep_dive_pass_2 | worker | 19.8s | ✓ |
| follow_up_check | decision | 11.7s | ✓ |
| deep_dive_pass_3 | worker | 18.8s | ✓ |
| cross_validation | worker | 17.8s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IVB8M3SZHSCS9|#145854 AWS ES Data Node CPU Utilization>* via CRM-conversations runbook: <https://platform.docs/alerts/runbooks/opensearch/alert-response-operational/#cpu|here> AlertValues: Hey, looks like one of the nodes in an AWS ES cluster is having high CPU usage. Please check the details below, Cluster: conversations-search Node: TN7asuUvQRS-yG5NCrqnhA CPU Utilization: 80.43721843070514% Dashboard Link: <https://grafana.platform.prd.msgsndr.net/d/eCN_s8yWk/aws-elasticsearch?orgId=1&amp;viewPanel=66&amp;var-domainName=conversations-search&amp;var-nodeId=TN7asuUvQRS-yG5NCrqnhA> *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IVB8M3SZHSCS9|#145854 AWS ES Data Node CPU Utilization>* via CRM-conversations runbook: <https://platform.docs/alerts/runbooks/opensearch/alert-response-operational/#cpu|here> AlertValues: Hey, looks like one of the nodes in an AWS ES cluster is having high CPU usage. Please check the details below, Cluster: conversations-search Node: TN7asuUvQRS-yG5NCrqnhA CPU Utilization: 80.43721843070514% Dashboard Link: <https://grafana.platform.prd.msgsndr.net/d/eCN_s8yWk/aws-elasticsearch?orgId=1&amp;viewPanel=66&amp;var-domainName=conversations-search&amp;var-nodeId=TN7asuUvQRS-yG5NCrqnhA>
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-30T16:21:05.156Z*