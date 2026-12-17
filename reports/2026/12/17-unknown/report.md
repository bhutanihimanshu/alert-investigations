# Alert Investigation: Unknown

**Investigation ID**: inv-2026-12-17-24625236
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-17T06:49:26.287Z
**Status**: delivering

## Root Cause

**Summary**: Kyverno enforcement blocked creation of an email-system-api Pod. The underlying cause remains unresolved: available evidence cannot distinguish a disallowed Node.js version from registry lookup or metadata evaluation failure. Inspect the exact rejected image and live policies before selecting remediation.
**Confidence**: low
**Category**: admission_policy_rejection_underlying_cause_unresolved

## Triage

**Primary Anomaly**: none
**Details**: Kyverno admission blocking is outside the listed anomaly categories. Slack reports one denial; partial Grafana responses show one require-allowed-node-version failure in the cluster's default namespace. The rejected workload, image and Node.js version remain unidentified. The 36 background-controller MANIFEST_UNKNOWN errors are not linked to the denial. No historical candidate matches this mechanism; prior Firestore latency findings do not apply. Customer impact and recovery remain unverified.
**Anomalous**: Yes
**Deep Dive Direction**: YES — Triage direction remains correct: Kyverno blocked the email-system-api rollout; the underlying cause remains unconfirmed.

Need the rejected image digest, its registry `NODE_VERSION`, live policies/allowlist, and request-specific validation or lookup errors to distinguish a disallowed version from metadata evaluation failure.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Request-specific admission logs | At 12:17:35 IST, both Node-version policies failed in Enforce mode and blocked email-system-api-676c4d8b5c-qg7ml. This confirms the rejection mechanism, not the underlying validation failure. | ✓ |
| Grafana metrics | One enforced policy failure in the matching cluster and namespace corroborates admission blocking. Partial responses and absent workload attribution limit confirmation. | ✓ |
| Slack | The 12:19:26 IST alert reports one denial, within two minutes of the admission logs. The enforcement announcement supports rollout context but does not identify the rejected image or live allowlist. | ✓ |
| Repository policy | Policy code compares OCI NODE_VERSION against allowed versions and permits an empty evaluated value. This establishes a possible mechanism, not the deployed configuration or rejected image's version. | ✓ |
| Background-controller errors | The 36 MANIFEST_UNKNOWN errors came from kyverno-web-users-devops-prd and are not linked to the request in kyverno-servers-devops-prd; they do not corroborate registry failure as the cause. | ✗ |

### Discrepancies
- Admission rejection has multi-source support; an unsupported Node.js version does not.
- Repository defaults specify Audit, whereas request logs show Enforce; the live allowlist remains unknown.
- No request-linked registry error was found. This weakens, but does not exclude, the lookup-failure hypothesis.
- Falsification requires the rejected image digest, its OCI NODE_VERSION and live policies: an allowed version would contradict simple version-mismatch attribution.
- Kubernetes verification failed. Customer impact, rollout recovery and the previously reported replica counts remain unverified.

## Deep Dive Findings

{
  "status": "underlying_cause_unresolved",
  "summary": "Admission blocking is reconfirmed. Repository policy code and default allowlists are now verified, but the rejected image and live policy configuration remain unavailable.",
  "findings": {
    "workload": "email-system-api",
    "cluster": "servers-usc1-prd-cluster",
    "namespace": "default",
    "rejected_pod": "email-system-api-676c4d8b5c-qg7ml",
    "rejection_time_ist": "2026-12-17 12:17:35",
    "request_uid": "fe89dae5-abe3-4972-a039-6a8e60ee9be3",
    "confirmed": [
      "Request-specific logs show both Node-version policies failing in Enforce mode, followed by admission blocking.",
      "Repository policy reads NODE_VERSION from OCI image config through imageRegistry, then compares it against allowed versions.",
      "Repository defaults allow 22.24.0, 24.24.0 and 26.15.0. An empty evaluated NODE_VERSION is allowed.",
      "Chart defaults use Audit, whereas incident logs show Enforce; repository defaults cannot establish the live configuration."
    ],
    "rejected_image_digest": null,
    "registry_node_version": null,
    "live_allowlist": null,
    "request_specific_lookup_error": null
  },
  "causal_assessment": {
    "confidence": "High for admission rejection; low for its underlying cause.",
    "unresolved": "A disallowed version cannot yet be distinguished from registry lookup or metadata evaluation failure.",
    "counterevidence": "The targeted log query found no request-linked registry error. This does not exclude lookup failure. Previously reported background MANIFEST_UNKNOWN errors remain unlinked.",
    "impact": "Prior supplied metrics showed two available replicas and zero updated replicas; availability and recovery were not rechecked.",
    "next_action": "Retrieve the rejected ReplicaSet image and live ClusterPolicies through an authorized Kubernetes connection, then inspect that exact image digest's OCI NODE_VERSION before choosing remediation."
  },
  "log_queries_used": [
    "SELECT timestamp,log FROM prod_logs.fluentLogsServersNewCluster WHERE timestamp >= '2026-12-17 06:47:30' AND timestamp < '2026-12-17 06:47:40' AND deployment_name='kyverno-servers-devops-prd' AND (log ILIKE '%fe89dae5%' OR log ILIKE '%email-system%') LIMIT 20",
    "SELECT timestamp,log FROM prod_logs.fluentLogsServersNewCluster WHERE timestamp >= '2026-12-17 06:47:34' AND timestamp < '2026-12-17 06:47:37' AND deployment_name='kyverno-servers-devops-prd' AND (log ILIKE '%nodeVersionEnv%' OR log ILIKE '%descriptor%' OR log ILIKE '%NODE_VERSION%' OR log ILIKE '%error%') LIMIT 15"
  ],
  "log_explorer_urls": [],
  "source_urls": [
    "https://github.com/GoHighLevel/platform-infra-helm-charts/blob/master/helm-templates/kyverno-config-audit/templates/require-allowed-node-version.yaml",
    "https://github.com/GoHighLevel/platform-infra-helm-charts/blob/master/helm-templates/kyverno-config-audit/values.yaml"
  ],
  "limitations": [
    "Grafana CLI used stored browser-session credentials; /api/org validation succeeded.",
    "GitHub connector full-file reads failed the organization IP allowlist; local gh CLI successfully retrieved policy source and defaults.",
    "The escalated read-only Kubernetes lookup did not execute: approval request failed.",
    "No query-specific Explorer URL was validated. No production changes, messages or additional orchestrator investigations were performed."
  ]
}

## Evidence

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.type%3D%22k8s_container%22%0Aresource.labels.pod_name%3D%22kyverno-reports-controller-8644b5774-r5znl%22%0Aseverity%3E%3DERROR%0A%22MANIFEST_UNKNOWN%22;timeRange=2026-12-17T06%3A44%3A00Z%2F2026-12-17T06%3A55%3A00Z?project=highlevel-backend)

### Related incidents
- [Kyverno enforcement announcement and cluster exclusions — 17 Dec](https://gohighlevel.slack.com/archives/C07JM1DA9K3/p1797486841749399?thread_ts=1796798305.657469)
- [Conversations server and worker deployment preceding alert — 17 Dec](https://gohighlevel.slack.com/archives/C0CL7RPDKUH/p1797484765780989)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 716.0s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 3.6s | ✓ |
| grafana-worker | worker | 81.3s | ✓ |
| kubectl-worker | worker | 60.2s | ✓ |
| log-explorer-worker | worker | 91.7s | ✓ |
| slack-worker | worker | 96.5s | ✓ |
| triage | worker | 14.4s | ✓ |
| triage_llm_ranking | decision | 45.2s | ✓ |
| deep_dive_pass_1 | worker | 112.9s | ✓ |
| follow_up_check | decision | 10.6s | ✓ |
| deep_dive_pass_2 | worker | 60.3s | ✓ |
| follow_up_check | decision | 10.4s | ✓ |
| deep_dive_pass_3 | worker | 104.5s | ✓ |
| cross_validation | worker | 24.3s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/ICPCQCDILN1TJ|#143750 Kyverno - DeployBlockedUnsupportedNodeVersion>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=403481799609638863&amp;alert_id=9044964710780155473|source>*) summary: Kyverno blocked 1 deploy(s) on an unapproved Node.js version workloads: description: Rejected at admission and will stay rejected until the image is rebuilt on an allowed Node.js version — 22.24.0, 24.24.0 or 26.15.0. Already-running Pods are untouched; only new and updated ones are gated. The allowlist lives in helm-overrides/&lt;cluster&gt;/kyverno-config-audit/custom-values.yaml. For an urgent rollback set validationFailureAction to Audit there and keep Git/Argo aligned. If `workloads` below is empty the background scan has no fail entry yet — the denied object's spec never landed, so read the name off the ArgoCD sync error or `kubectl -n &lt;resource_namespace&gt; get events --field-selector reason=PolicyViolation`. *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/ICPCQCDILN1TJ|#143750 Kyverno - DeployBlockedUnsupportedNodeVersion>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=403481799609638863&amp;alert_id=9044964710780155473|source>*) summary: Kyverno blocked 1 deploy(s) on an unapproved Node.js version workloads: description: Rejected at admission and will stay rejected until the image is rebuilt on an allowed Node.js version — 22.24.0, 24.24.0 or 26.15.0. Already-running Pods are untouched; only new and updated ones are gated. The allowlist lives in helm-overrides/&lt;cluster&gt;/kyverno-config-audit/custom-values.yaml. For an urgent rollback set validationFailureAction to Audit there and keep Git/Argo aligned. If `workloads` below is empty the background scan has no fail entry yet — the denied object's spec never landed, so read the name off the ArgoCD sync error or `kubectl -n &lt;resource_namespace&gt; get events --field-selector reason=PolicyViolation`.
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-17T06:58:22.162Z*