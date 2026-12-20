# Alert Investigation: Unknown

**Investigation ID**: inv-2026-12-20-f2327e87
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-20T22:39:20.282Z
**Status**: delivering

## Root Cause

**Summary**: Alerts report Kyverno Node.js admission-policy rejection for email-system-api and fobs-api. The rejected versions, triggering change, and causal relationship to fobs-api unavailability remain unverified. Confirm FailedCreate events, image provenance, live policies, and rollout timing before attributing impact or recommending a rebuild.
**Confidence**: low
**Category**: admission_policy_rejection_unverified

## Triage

**Primary Anomaly**: none
**Details**: The detected alert is Kyverno DeployBlockedUnsupportedNodeVersion for email-system-api and fobs-api; CRM-conversations is a routing label. Partial metrics show email-system-api at 2/2 available replicas and fobs-api at 0/2 in both clusters. Admission rejection details and any connection to fobs-api availability remain unverified. No historical candidate matches this mechanism; prior Firestore incidents are unrelated.
**Anomalous**: Yes
**Deep Dive Direction**: YES — The triage direction remains correct: Kyverno is blocking email-system-api Pod creation. The trigger and connection to fobs-api unavailability remain unverified.

Need both clusters’ ReplicaSet FailedCreate events, rejected image digests and Node.js versions, live policy allowlists and change timing, ArgoCD revisions/sync status, build provenance, and complete fobs-api availability history to establish outage onset and whether admission blocking prevented recovery.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Grafana metrics | Partial results show email-system-api at 2/2 available replicas and fobs-api at 0/2 in both clusters. These establish observed availability, not the admission-blocking cause. | ✗ |
| Historical metrics | Returned fobs-api samples show zero available replicas as early as December 2, weakening attribution of initial unavailability to December 18 patch guidance. Coverage is partial and not independent of Grafana. | ✗ |
| Slack | Repeated alerts report Node.js admission rejection. Patch guidance provides context but does not identify rejected images, live policy changes, or a triggering build. | ✓ |
| ClickHouse logs | Four sampled MANIFEST_UNKNOWN errors concern other workloads and do not corroborate rejection of either named deployment. The expanded query remained pending. | ✗ |
| Kubernetes | Access failed; admission events, rejected image versions, and live policy definitions could not be verified. | ✗ |

### Discrepancies
- No two independent sources establish the causal chain from image or policy change to admission rejection and availability impact.
- Triage describes email-system-api creation blocking as established, but supplied evidence lacks independently verified admission events.
- December 2 fobs-api samples challenge a December 18 outage-origin hypothesis; they do not exclude admission blocking preventing later recovery.
- All metric responses were partial; missing traffic series and failed queries cannot establish absence of impact.
- CRM-conversations is a routing label. Incident-filtered evidence links were not validated, and the supplied legacy log URL concerns unrelated errors.

## Deep Dive Findings

{
  "status": "partial_blocked",
  "summary": "New evidence suggests fobs-api unavailability predates the December 18 Node.js patch guidance. The rejected images, live allowlists, triggering change, and whether admission blocking prevented recovery remain unverified.",
  "findings": [
    {
      "workload": "fobs-api",
      "verified_this_pass": true,
      "evidence": "Maximum available replicas across returned samples in a 30-day query was 0 in both servers-usc1-prd-cluster and web-users-servers-usc1-prd-cluster.",
      "earliest_returned_sample_ist": {
        "servers": "2026-12-02 19:22:30",
        "web_users": "2026-12-02 19:22:49"
      },
      "interpretation": "This weakens attribution of the initial unavailability to the December 18 patch guidance. Admission blocking could still prevent recovery, but that is not established.",
      "limitations": "Both metric responses returned isPartial=true. The requested 30-day window contains samples beginning December 2; continuous coverage and actual outage onset are unverified."
    },
    {
      "workload": "email-system-api",
      "verified_this_pass": false,
      "prior_evidence": "Earlier passes established repeated Pod CREATE rejection under require-allowed-node-version and require-node-security-patch-audit.",
      "causal_boundary": "Those rejections do not establish disruption of existing pods or identify the rejected image digest and Node.js version."
    }
  ],
  "blockers": [
    "Servers-cluster FailedCreate event query failed with connection resets and deadline exceeded.",
    "Automatic approval handling rejected the read-only outside-sandbox retry.",
    "Parallel delegation failed because the agent thread could not load.",
    "Expanded ClickHouse query had not returned at finalization; it provides no negative evidence."
  ],
  "unresolved": [
    "Both clusters' ReplicaSet FailedCreate messages and rejected image digests/Node.js versions.",
    "Live policy allowlists and policy-change timestamps.",
    "ArgoCD revisions, sync status, and build provenance.",
    "Complete fobs-api availability history and whether admission blocking prevented recovery."
  ],
  "metric_queries_used": [
    "max_over_time(kube_deployment_status_replicas_available{deployment=\"fobs-api\"}[30d])",
    "tfirst_over_time(kube_deployment_status_replicas_available{deployment=\"fobs-api\"}[30d])"
  ],
  "log_queries_used": [
    {
      "status": "pending_at_finalization",
      "sql": "SELECT deployment_name,count() AS n,min(timestamp) AS first,max(timestamp) AS last,substring(any(log),1,3000) AS sample FROM prod_logs.fluentLogsAllClusters WHERE timestamp >= '2026-12-18 00:00:00' AND timestamp < '2026-12-20 23:15:00' AND (deployment_name ILIKE '%kyverno%' OR deployment_name ILIKE '%argocd%') AND log ILIKE '%fobs-api%' GROUP BY deployment_name"
    }
  ],
  "log_explorer_urls": [],
  "assessment": {
    "confidence": "Low for root cause; partial metric evidence supports pre-existing fobs-api unavailability.",
    "next_action": "Restore read-only cluster access to retrieve admission events, deployment image references and policy definitions; correlate these with ArgoCD and build records before recommending a rebuild."
  },
  "access": "Existing Grafana session validated through /api/org. No production changes, messages, or new orchestrator investigation."
}

## Evidence

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.type%3D%22k8s_container%22%0Aresource.labels.pod_name%3D%22kyverno-reports-controller-6fcb6945c4-c6vq8%22%0Aseverity%3E%3DERROR%0A%22MANIFEST_UNKNOWN%22;timeRange=2026-12-20T22%3A29%3A00Z%2F2026-12-20T22%3A40%3A00Z?project=highlevel-backend)

### Related incidents
- [Same deployment-block pattern; prior investigation inconclusive — 20 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1797775402719759)
- [Node.js rebuild guidance and staging/production policy difference — 18 Dec](https://gohighlevel.slack.com/archives/C07JM1DA9K3/p1797566910273999)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 1038.2s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 3.0s | ✓ |
| grafana-worker | worker | 89.6s | ✓ |
| kubectl-worker | worker | 54.0s | ✓ |
| log-explorer-worker | worker | 77.2s | ✓ |
| slack-worker | worker | 60.6s | ✓ |
| triage | worker | 14.9s | ✓ |
| triage_llm_ranking | decision | 43.4s | ✓ |
| deep_dive_pass_1 | worker | 90.4s | ✓ |
| follow_up_check | decision | 11.4s | ✓ |
| deep_dive_pass_2 | worker | 437.4s | ✓ |
| follow_up_check | decision | 9.8s | ✓ |
| deep_dive_pass_3 | worker | 125.5s | ✓ |
| cross_validation | worker | 20.8s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/ID5ZBAP1VFRST|#144058 Kyverno - DeployBlockedUnsupportedNodeVersion>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=403481799609638863&amp;alert_id=9044964710780155473|source>*) summary: Kyverno blocked 1 deploy(s) on an unapproved Node.js version workloads: Deployment/email-system-api, Deployment/fobs-api description: Rejected at admission and will stay rejected until the image is rebuilt on an allowed Node.js version — 22.24.0, 24.24.0, 26.15.0 or 26.15.1. Already-running Pods are untouched; only new and updated ones are gated. The allowlist lives in helm-overrides/&lt;cluster&gt;/kyverno-config-audit/custom-values.yaml. For an urgent rollback set validationFailureAction to Audit there and keep Git/Argo aligned. If `workloads` below is empty the background scan has no fail entry yet — the denied object's spec never landed, so read the name off the ArgoCD sync error or `kubectl -n &lt;resource_namespace&gt; get events --field-selector reason=PolicyViolation`. *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/ID5ZBAP1VFRST|#144058 Kyverno - DeployBlockedUnsupportedNodeVersion>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=403481799609638863&amp;alert_id=9044964710780155473|source>*) summary: Kyverno blocked 1 deploy(s) on an unapproved Node.js version workloads: Deployment/email-system-api, Deployment/fobs-api description: Rejected at admission and will stay rejected until the image is rebuilt on an allowed Node.js version — 22.24.0, 24.24.0, 26.15.0 or 26.15.1. Already-running Pods are untouched; only new and updated ones are gated. The allowlist lives in helm-overrides/&lt;cluster&gt;/kyverno-config-audit/custom-values.yaml. For an urgent rollback set validationFailureAction to Audit there and keep Git/Argo aligned. If `workloads` below is empty the background scan has no fail entry yet — the denied object's spec never landed, so read the name off the ArgoCD sync error or `kubectl -n &lt;resource_namespace&gt; get events --field-selector reason=PolicyViolation`.
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-20T22:55:18.705Z*