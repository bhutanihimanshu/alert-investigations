# Alert Investigation: HighCPU

**Investigation ID**: inv-2026-12-01-c2215831
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: conversations-search
**Channel**: slack
**Detected**: 2026-12-01T15:14:16.379Z
**Status**: delivering

## Root Cause

**Summary**: Undetermined. No two independent sources establish a causal chain for the reported CPU elevation on conversations-search node beMXN02qTGehmTJ8OfgWBA at 20:44:16 IST on December 1. Authenticated node metrics and mapped production logs are required to distinguish indexing pressure, expensive searches or other causes; recovery is also unverified.
**Confidence**: low
**Category**: unknown

## Triage

**Primary Anomaly**: cpu_high
**Details**: Alert reports 87.49% CPU on conversations-search OpenSearch node beMXN02qTGehmTJ8OfgWBA at 20:44:16 IST on Dec 1. CPU duration, baseline and fleet distribution remain unverified because Grafana authentication failed. GCP queries targeted the routing label CRM-conversations rather than an identified workload; their empty results cannot establish health. Historical indexing-pressure and query-cost RCAs are hypotheses only; no current mechanism is confirmed.
**Anomalous**: Yes
**Deep Dive Direction**: YES — The triage direction remains correct; no current evidence points elsewhere. Root cause is unconfirmed.

Restore authenticated Grafana and production ClickStack access to collect node-versus-fleet CPU, duration, seven-day baseline, indexing/search rates, write queues/rejections, JVM pressure, verified production endpoint mappings, producer logs, and deployment/configuration/backfill changes around 20:44:16 IST on Dec 1.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Grafana | HTTP 401 prevented independent verification of reported 87.49% CPU, duration, baseline and node-versus-fleet distribution. | ✗ |
| GCP logs and Cloud Monitoring | Queries used the unverified container name CRM-conversations. Logging access was denied; empty metric results cannot establish workload health or explain OpenSearch CPU. | ✗ |
| Slack | Confirms alert context and acknowledgement, but no human diagnosis or recovery confirmation. Reported indexing-worker deployment occurred approximately nine hours earlier; production backfill execution is unproven. | ✗ |
| Deep dive | Grafana and HyperDX authentication failed. Automated claims concerning crm-contacts-production do not corroborate the affected conversations-search node. | ✗ |

### Discrepancies
- Repeated CPU values across outputs derive from the same alert payload, not independent measurements.
- The affected resource is a managed OpenSearch node; Kubernetes restart, probe and HPA findings are inapplicable without an identified producer workload.
- Triage marks the event anomalous, but baseline deviation and sustained CPU elevation remain unverified.
- Empty arrays and false/none fields represent missing checks, not verified absence of errors, changes or infrastructure impact.
- Falsification remains incomplete: production dependency mappings and temporal correlation between indexing/search activity and CPU were not verified. Deployment timing, staging backfill discussion and nearby alerts do not establish causality.

## Deep Dive Findings

{
  "status": "blocked",
  "rootCause": null,
  "confidence": "low",
  "resource": {
    "domain": "conversations-search",
    "nodeId": "beMXN02qTGehmTJ8OfgWBA",
    "alertTime": "2026-12-01T20:44:16+05:30",
    "reportedCpuPercent": 87.49,
    "independentlyVerified": false
  },
  "freshFindings": [
    "Grafana /api/org and HyperDX /api/sources both returned HTTP 401 using saved sessions.",
    "Slack authentication passed. The original alert thread still contains no human diagnosis or recovery confirmation.",
    "The database-channel thread contains automated claims without underlying metrics and includes reports about a different domain, crm-contacts-production. These cannot establish this node's cause or recovery.",
    "The local GCP skill documents production logging's November 24 migration to ClickStack. Repeating the earlier GCP queries would not resolve the evidence gap."
  ],
  "accessLimitations": [
    "No native Grafana, ClickStack or authenticated browser connector is exposed.",
    "Session Keeper requires persistent-profile and credential writes outside permitted directories; authentication could not be restored.",
    "The available HyperDX skill documents staging access; production source access remains unverified.",
    "Subagent launch failed because its thread context could not be loaded."
  ],
  "missingEvidence": [
    "Node-versus-fleet CPU, spike duration and seven-day baseline",
    "Indexing/search rates, write queues, rejection increments and JVM pressure",
    "Verified production endpoint mappings and incident producer logs",
    "Deployment, configuration or production backfill changes near the alert"
  ],
  "sources": [
    "https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796138056379949",
    "https://gohighlevel.slack.com/archives/C09JSAXKKG8/p1796138056222189"
  ],
  "logQueriesUsed": [],
  "logExplorerUrls": [],
  "nextAction": "Resume in an executor with authenticated Grafana and production ClickStack access. Collect incident metrics and mapped producer logs before attributing CPU to indexing, searches or a backfill.",
  "changesMade": false
}

## Evidence

### Dashboards (incident window)
- [Aws Elasticsearch — panel 66](https://prod.grafana.leadconnectorhq.com/d/eCN_s8yWk/aws-elasticsearch?orgId=1&viewPanel=66&var-domainName=conversations-search&var-nodeId=beMXN02qTGehmTJ8OfgWBA)

### Related incidents
- [Indexing-worker lock-duration deployment completed — 1 Dec](https://gohighlevel.slack.com/archives/C0CL7RPDKUH/p1796035026984429)
- [Participant-search backfill and staging sync defect — 30 Nov](https://gohighlevel.slack.com/archives/C0CL7RPDKUH/p1796008606663969)
- [Bulk-email backlog above 1 million near CPU firing — 1 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796138305770579)
- [Grammar API errors; team reports fix under QA — 1 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796131995707399)
- [Related thread](https://gohighlevel.slack.com/archives/C09JSAXKKG8/p1796138056222189)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 599.9s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 121.5s | ✗ grafana: expired |
| grafana-worker | worker | 27.5s | ✓ |
| kubectl-worker | worker | 14.1s | ✓ |
| log-explorer-worker | worker | 54.3s | ✓ |
| slack-worker | worker | 87.3s | ✓ |
| triage | worker | 14.7s | ✓ |
| triage_llm_ranking | decision | 21.7s | ✓ |
| deep_dive_pass_1 | worker | 75.8s | ✓ |
| follow_up_check | decision | 10.9s | ✓ |
| deep_dive_pass_2 | worker | 87.7s | ✓ |
| follow_up_check | decision | 10.7s | ✓ |
| deep_dive_pass_3 | worker | 56.8s | ✓ |
| cross_validation | worker | 16.8s | ✓ |

## Alert Context

```
||*<https://prod.grafana.leadconnectorhq.com/a/grafana-oncall-app/alert-groups/IBCYARFWUP2IJ|#141433 AWS ES Data Node CPU Utilization>* via CRM-conversations runbook: <https://platform.docs/alerts/runbooks/opensearch/alert-response-operational/#cpu|here> AlertValues: Hey, looks like one of the nodes in an AWS ES cluster is having high CPU usage. Please check the details below, Cluster: conversations-search Node: beMXN02qTGehmTJ8OfgWBA CPU Utilization: 87.49314729992058% Dashboard Link: https://prod.grafana.leadconnectorhq.com/d/eCN_s8yWk/aws-elasticsearch?orgId=1&viewPanel=66&var-domainName=conversations-search&var-nodeId=beMXN02qTGehmTJ8OfgWBA *<https://prod.grafana.leadconnectorhq.com/a/grafana-oncall-app/alert-groups/IBCYARFWUP2IJ|#141433 AWS ES Data Node CPU Utilization>* via CRM-conversations runbook: <https://platform.docs/alerts/runbooks/opensearch/alert-response-operational/#cpu|here> AlertValues: Hey, looks like one of the nodes in an AWS ES cluster is having high CPU usage. Please check the details below, Cluster: conversations-search Node: beMXN02qTGehmTJ8OfgWBA CPU Utilization: 87.49314729992058% Dashboard Link: <https://prod.grafana.leadconnectorhq.com/d/eCN_s8yWk/aws-elasticsearch?orgId=1&amp;viewPanel=66&amp;var-domainName=conversations-search&amp;var-nodeId=beMXN02qTGehmTJ8OfgWBA>
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-01T15:39:10.058Z*