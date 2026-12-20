# Alert Investigation: Unknown

**Investigation ID**: inv-2026-12-20-53c9c52c
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-20T14:03:22.719Z
**Status**: delivering

## Root Cause

**Summary**: Unsupported Node.js admission rejection is reported but not independently confirmed for either deployment in the target cluster. The trigger, build provenance and service impact remain unresolved; no root cause meets the two-independent-source requirement.
**Confidence**: low
**Category**: undetermined

## Triage

**Primary Anomaly**: none
**Details**: The anomaly is a firing Kyverno admission-policy alert naming Deployment/email-system-api and Deployment/fobs-api, outside the listed resource/traffic/error categories. Unsupported Node.js versions are the reported rejection reason; rejected images and denial events remain unverified. CRM-conversations is routing context. Sampled email-system-api resources show no anomaly, but partial metrics and unavailable Kubernetes evidence prevent confirming service health. None of the historical candidates establishes a matching RCA.
**Anomalous**: Yes
**Deep Dive Direction**: YES — continue investigating Kyverno Node-version admission rejections, but focus on `servers-usc1-prd-cluster`; the verified denial belongs to a different cluster and does not confirm this incident.

Need cluster-specific admission records for both deployments, rejected ReplicaSet image digests and OCI `NODE_VERSION`, build provenance/base-image reuse, and the live policy revision to determine root cause.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Grafana | Confirms a firing admission-policy alert in servers-usc1-prd-cluster. Partial metrics do not establish rejected image versions or service impact. | ✓ |
| Slack | Alert names email-system-api and fobs-api and reports unsupported Node.js versions. Release discussion supplies policy context, but no triggering deployment was verified. | ✓ |
| Kyverno logs | Retrieved records belong to web-users-servers-usc1-prd-cluster, a different cluster; they cannot corroborate the target incident. | ✗ |
| Kubernetes | API access failed; rejected ReplicaSets, image digests, live policy and rollout status remain unavailable. | ✗ |
| Application logs | Queries returned no matching histogram data. Initial filtering used the routing label CRM-conversations; results cannot establish workload health or absence of errors. | ✗ |

### Discrepancies
- Grafana and Slack corroborate the alert signal, not independent links in the causal chain.
- Admission-log cluster identity differs from the alert's target cluster.
- Observation windows differ; the initial log window and later live metrics cannot establish temporal correlation.
- No evidence verifies stale base-image reuse, Skip Build usage, rejected Node.js versions, recovery or an outage.
- Falsification check remains incomplete: compare target-cluster denial records and rejected image NODE_VERSION against the policy revision active at denial time. A compliant image or different denial reason would disprove unsupported-version attribution.

## Deep Dive Findings

{
  "status": "blocked",
  "confidence": "low",
  "summary": "No admission evidence for servers-usc1-prd-cluster was established. The queried Kyverno logs cover only web-users-servers-usc1-prd-cluster, so they cannot confirm this incident.",
  "findings": [
    {
      "finding": "Target-cluster logging coverage is unestablished",
      "window_ist": "2026-12-20 17:30 through 2026-12-21 00:30",
      "evidence": "Server-side aggregation returned 41,365 admission-controller records, all labeled web-users-servers-usc1-prd-cluster; 75 mention email-system-api and none mention fobs-api.",
      "limitation": "These are log-record counts, not distinct denials. Missing target-cluster records do not prove absence of rejections."
    },
    {
      "finding": "Kubernetes verification remains blocked",
      "evidence": "The explicit servers-usc1-prd-cluster deployment request encountered a connection reset to 10.68.64.2:443 and a deadline error. Automatic approval review rejected the outside-sandbox ReplicaSet retry with 'approval request failed'."
    }
  ],
  "root_cause": null,
  "unresolved": [
    "Target-cluster admission records for both deployments.",
    "Rejected ReplicaSet digests and their OCI NODE_VERSION values.",
    "Build provenance, Skip Build usage and base-image reuse.",
    "Live policy revision and desired-versus-ready replicas."
  ],
  "next_action": "Obtain read-only target-cluster API access or its admission-log source; retrieve rejected ReplicaSets and policy revisions before attributing the rejection to stale images or recommending a rebuild.",
  "log_queries_used": [
    "SELECT timestamp,deployment_name,labels,substring(log,1,5000) message FROM prod_logs.fluentLogsAllClusters WHERE timestamp >= '2026-12-20 12:00:00' AND timestamp < '2026-12-20 19:00:00' AND deployment_name ILIKE '%kyverno%' AND (log LIKE '%email-system-api%' OR log LIKE '%fobs-api%') ORDER BY timestamp LIMIT 20",
    "SELECT labels['cluster_name'] cluster,deployment_name,count() records,countIf(log LIKE '%email-system-api%') email_records,countIf(log LIKE '%fobs-api%') fobs_records FROM prod_logs.fluentLogsAllClusters WHERE timestamp >= '2026-12-20 12:00:00' AND timestamp < '2026-12-20 19:00:00' AND deployment_name ILIKE '%kyverno%' GROUP BY cluster,deployment_name"
  ],
  "log_explorer_urls": [],
  "access_path": "Existing Grafana CLI session validated through /api/org; ClickHouse datasource queries; explicit Kubernetes context.",
  "changes_made": false
}

## Evidence

### Related incidents
- [Node.js patch rollout and staging-versus-production allowlist discussion](https://gohighlevel.slack.com/archives/C07JM1DA9K3/p1797566910273999)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 670.5s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 4.2s | ✓ |
| grafana-worker | worker | 80.5s | ✓ |
| kubectl-worker | worker | 74.5s | ✓ |
| log-explorer-worker | worker | 77.7s | ✓ |
| slack-worker | worker | 60.3s | ✓ |
| triage | worker | 14.7s | ✓ |
| triage_llm_ranking | decision | 44.5s | ✓ |
| deep_dive_pass_1 | worker | 101.3s | ✓ |
| follow_up_check | decision | 10.0s | ✓ |
| deep_dive_pass_2 | worker | 89.8s | ✓ |
| follow_up_check | decision | 11.1s | ✓ |
| deep_dive_pass_3 | worker | 81.8s | ✓ |
| cross_validation | worker | 19.9s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/ICCKQ5SP7QML8|#144038 Kyverno - DeployBlockedUnsupportedNodeVersion>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=403481799609638863&alert_id=9044964710780155473|source>*) summary: Kyverno blocked 1 deploy(s) on an unapproved Node.js version workloads: Deployment/email-system-api, Deployment/fobs-api description: Rejected at admission and will stay rejected until the image is rebuilt on an allowed Node.js version — 22.24.0, 24.24.0, 26.15.0 or 26.15.1. Already-running Pods are untouched; only new and updated ones are gated. The allowlist lives in helm-overrides/<cluster>/kyverno-config-audit/custom-values.yaml. For an urgent rollback set validationFailureAction to Audit there and keep Git/Argo aligned. If `workloads` below is empty the background scan has no fail entry yet — the denied object's spec never landed, so read the name off the ArgoCD sync error or `kubectl -n <resource_namespace> get events --field-selector reason=PolicyViolation`. :package: Showing the last alert only out of 21 total. Visit <https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/ICCKQ5SP7QML8|the plugin page> to see them all. *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/ICCKQ5SP7QML8|#144038 Kyverno - DeployBlockedUnsupportedNodeVersion>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=403481799609638863&amp;alert_id=9044964710780155473|source>*) summary: Kyverno blocked 1 deploy(s) on an unapproved Node.js version workloads: Deployment/email-system-api, Deployment/fobs-api description: Rejected at admission and will stay rejected until the image is rebuilt on an allowed Node.js version — 22.24.0, 24.24.0, 26.15.0 or 26.15.1. Already-running Pods are untouched; only new and updated ones are gated. The allowlist lives in helm-overrides/&lt;cluster&gt;/kyverno-config-audit/custom-values.yaml. For an urgent rollback set validationFailureAction to Audit there and keep Git/Argo aligned. If `workloads` below is empty the background scan has no fail entry yet — the denied object's spec never landed, so read the name off the ArgoCD sync error or `kubectl -n &lt;resource_namespace&gt; get events --field-selector reason=PolicyViolation`. :package: Showing the last alert only out of 21 total. Visit <https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/ICCKQ5SP7QML8|the plugin page> to see them all.
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-20T18:47:44.132Z*