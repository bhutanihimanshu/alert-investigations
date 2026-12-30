# Alert Investigation: AWSOpenSearchDataNodeCPU

**Investigation ID**: inv-2026-12-30-b48ea806
**Workload**: conversations-search
**Container**: conversations-search
**Cluster**: conversations-search
**Channel**: slack
**Detected**: 2026-12-30T16:14:36.798Z
**Status**: delivering

## Root Cause

**Summary**: Unconfirmed. Available evidence establishes only a reported CPU alert. No validated symptom-to-impact-to-metric causal chain exists, and recovery remains unknown.
**Confidence**: low
**Category**: unknown

## Triage

**Primary Anomaly**: cpu_high
**Details**: Alert 145855 reports CPU utilization of 75.46138662800368% for DomainName=conversations-search, NodeId=PqcaSsk7RQKiYWYbTHdN-g. isAnomalous reflects the reported CPU alert; deviation from baseline is unverified. Grafana returned HTTP 401, and Slack provides no diagnosis or recovery confirmation.
**Anomalous**: Yes
**Deep Dive Direction**: YES — the CPU investigation direction remains correct; no evidence points elsewhere, but root cause is unconfirmed.

Need valid existing read-only Grafana access without credential refresh, validated datasource/region/ClientId/node dimensions, and incident-versus-baseline/peer metrics: CPU, search/indexing rates, latency, JVM pressure, rejections and segments. These are needed to distinguish workload from background activity and verify recovery.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Source alert and Slack thread | Report CPU of 75.46138662800368% for conversations-search node PqcaSsk7RQKiYWYbTHdN-g at 2026-12-30T16:14:36.798Z. These represent the same originating evidence; no diagnosis or recovery confirmation is present. | ✓ |
| Grafana investigation | HTTP 401 prevented metric inspection and validation of datasource, region, ClientId and node dimensions. No independent causal evidence is available. | ✓ |
| Deep dive | Reuses supplied findings and establishes no cause; it is not independent corroboration. | ✓ |

### Discrepancies
- No root-cause finding meets the requirement for two independent supporting sources.
- Reported elevated CPU does not establish baseline deviation, duration, user impact or causation.
- Slack search missed the readable source alert; missing search results cannot exclude related incidents.
- Falsification remains unavailable: workload attribution requires aligned CPU and search/indexing-rate comparisons against baseline and peers. No coincident workload increase would weaken that hypothesis; background activity is also untested.
- The supplied dashboard URL is a reference, not evidence that metrics were inspected.

## Deep Dive Findings

{
  "alert_id": "145855",
  "status": "blocked",
  "scope": {
    "DomainName": "conversations-search",
    "NodeId": "PqcaSsk7RQKiYWYbTHdN-g",
    "alert_time": "2026-12-30T16:14:36.798Z"
  },
  "findings": {
    "evidence_basis": "Provided investigation results; no new independent corroboration.",
    "reported_cpu_percent": 75.46138662800368,
    "cause_assessment": "No specific cause was established. Request load and background activity remain untested hypotheses; neither can be supported or disproved with the available evidence.",
    "current_evidence": [
      "The alert reports elevated CPU, but baseline deviation, duration and current CPU are unverified.",
      "The supplied source-thread read contains no diagnosis, mitigation or recovery confirmation.",
      "The supplied Grafana access check returned HTTP 401 before dashboard targets could be validated."
    ],
    "historical_hypotheses": [],
    "root_cause": "Unconfirmed",
    "root_cause_confidence": "low",
    "recovery_status": "Unknown"
  },
  "blockers": [
    "Grafana access failed; credential refresh is prohibited.",
    "Datasource, region, ClientId and complete node dimensions remain unvalidated.",
    "Incident-versus-baseline and peer comparisons for CPU, search/indexing rates, search latency, JVM pressure, rejections and segments are unavailable.",
    "Slack searches missed the readable source alert; search absence cannot exclude related incidents.",
    "Repeated reads are not independent corroboration. Metrics alone cannot identify a specific hot thread."
  ],
  "supporting_dashboard_urls": [],
  "supporting_thread_urls": [
    "https://gohighlevel.enterprise.slack.com/archives/C097UPY34QJ/p1798647276798429"
  ],
  "log_queries": [],
  "log_explorer_urls": []
}

## Evidence

### Dashboards (incident window)
- [Aws Elasticsearch — panel 66](https://grafana.platform.prd.msgsndr.net/d/eCN_s8yWk/aws-elasticsearch?orgId=1&viewPanel=66&var-domainName=conversations-search&var-nodeId=PqcaSsk7RQKiYWYbTHdN-g)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 11

**Total worker time**: 342.0s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 123.9s | ✗ grafana: expired |
| grafana-worker | worker | 43.1s | ✓ |
| slack-worker | worker | 48.6s | ✓ |
| triage | worker | 14.3s | ✓ |
| triage_llm_ranking | decision | 11.5s | ✓ |
| deep_dive_pass_1 | worker | 18.8s | ✓ |
| follow_up_check | decision | 11.4s | ✓ |
| deep_dive_pass_2 | worker | 19.5s | ✓ |
| follow_up_check | decision | 12.1s | ✓ |
| deep_dive_pass_3 | worker | 19.8s | ✓ |
| cross_validation | worker | 19.1s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I3FBF63M2XFAF|#145855 AWS ES Data Node CPU Utilization>* via CRM-conversations runbook: <https://platform.docs/alerts/runbooks/opensearch/alert-response-operational/#cpu|here> AlertValues: Hey, looks like one of the nodes in an AWS ES cluster is having high CPU usage. Please check the details below, Cluster: conversations-search Node: PqcaSsk7RQKiYWYbTHdN-g CPU Utilization: 75.46138662800368% Dashboard Link: <https://grafana.platform.prd.msgsndr.net/d/eCN_s8yWk/aws-elasticsearch?orgId=1&amp;viewPanel=66&amp;var-domainName=conversations-search&amp;var-nodeId=PqcaSsk7RQKiYWYbTHdN-g> *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I3FBF63M2XFAF|#145855 AWS ES Data Node CPU Utilization>* via CRM-conversations runbook: <https://platform.docs/alerts/runbooks/opensearch/alert-response-operational/#cpu|here> AlertValues: Hey, looks like one of the nodes in an AWS ES cluster is having high CPU usage. Please check the details below, Cluster: conversations-search Node: PqcaSsk7RQKiYWYbTHdN-g CPU Utilization: 75.46138662800368% Dashboard Link: <https://grafana.platform.prd.msgsndr.net/d/eCN_s8yWk/aws-elasticsearch?orgId=1&amp;viewPanel=66&amp;var-domainName=conversations-search&amp;var-nodeId=PqcaSsk7RQKiYWYbTHdN-g>
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-30T16:26:48.088Z*