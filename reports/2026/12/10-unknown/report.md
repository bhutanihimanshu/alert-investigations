# Alert Investigation: Unknown

**Investigation ID**: inv-2026-12-10-bbe88f8d
**Workload**: CRM-conversations
**Container**: CRM-conversations
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-10T07:38:20.393Z
**Status**: delivering

## Root Cause

**Summary**: Unverified. The reported symptom is a Kyverno admission rejection for an unsupported Node.js version. No independent evidence establishes the rejected image, triggering policy change or rollout impact. Confirm the matching admission or ArgoCD denial, compare image NODE_VERSION with the effective policy, and verify rollout replicas before prescribing remediation.
**Confidence**: low
**Category**: undetermined

## Triage

**Primary Anomaly**: none
**Details**: The alert reports one Kyverno deployment admission rejection for an unsupported Node.js version at 13:08:20 IST. This is a deployment-policy anomaly; runtime metrics are unavailable. Workload, cluster, environment and rejected image remain unidentified. The staging announcement's allowlist differs from the alert text. No historical candidate matches this signature; earlier Firestore latency and webhook connectivity failures do not explain it.
**Anomalous**: Yes
**Deep Dive Direction**: YES — The triage direction remains correct: investigate a Kyverno admission-policy denial. Root cause and rollout impact remain unverified.

Need cluster/namespace labels, the ArgoCD sync denial or Kyverno admission event around 12:53–13:08 IST, denied resource and image digest, image OCI `NODE_VERSION`, and all applicable live policies/allowlists. Separately verify rollout status and desired, updated, and available replicas.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Slack alert and deployment context | The alert reports one Kyverno Node-version admission rejection at 13:08:20 IST. The denied workload, image and cluster are unidentified. Nearby staging enforcement and deployment announcements establish timing, not causality. | ✓ |
| Grafana and Cloud Monitoring | Grafana access failed. Monitoring returned no series for CRM-conversations, an unverified container label. Neither admission failure nor runtime health was independently confirmed. | ✗ |
| Kubernetes | The event query failed against a cluster not confirmed as affected. No admission event, effective policy or rollout state was retrieved. | ✗ |
| GCP Cloud Logging | The admission-failure query returned PERMISSION_DENIED. Empty results are unavailable evidence, not evidence that no failures occurred. | ✗ |

### Discrepancies
- The alert lists allowed versions 22.23.4, 24.22.1 and 26.12.1; the staging announcement lists 22.24.0, 24.24.0 and 26.15.0. The effective policy is unknown.
- Production enforcement cannot be inferred from a staging announcement or concurrent production builds.
- Claims that existing pods were unaffected remain alert text, without independent replica or runtime verification.
- Multiple worker summaries repeat the same alert; they do not meet the two-independent-source requirement.
- Falsification remains pending: match the actual denial to its image digest and applicable policy. An allowed image version or a different denial reason would contradict unsupported-version attribution.

## Deep Dive Findings

{
  "status": "blocked",
  "confidence": "low",
  "summary": "The admission-policy denial remains the investigation target. This pass could not identify the rejected resource or verify rollout impact.",
  "incident_window": {
    "start_ist": "2026-12-10T12:53:00+05:30",
    "end_ist": "2026-12-10T13:08:20+05:30"
  },
  "findings": [
    {
      "finding": "The saved original alert contains no cluster, namespace, rejected resource or image identification. CRM-conversations is insufficient to select a workload.",
      "source": "https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796888300393199"
    },
    {
      "finding": "A direct Cloud Logging query returned PERMISSION_DENIED for all log views. Its empty result array does not establish absence of admission failures."
    },
    {
      "finding": "Grafana session validation and direct vmalert label retrieval both failed with connection resets. Admission logs, effective policies and replica health could not be retrieved."
    }
  ],
  "root_cause": null,
  "unverified": [
    "Cluster, namespace and denied resource",
    "Admission timestamp, rejected image digest and OCI NODE_VERSION",
    "All applicable live policies and allowlists",
    "Rollout status and desired, updated and available replicas",
    "Whether the staging enforcement announcement caused this denial"
  ],
  "log_queries_used": [
    {
      "backend": "GCP Cloud Logging",
      "project": "highlevel-backend",
      "query": "timestamp>=\"2026-12-10T07:23:00Z\" timestamp<=\"2026-12-10T07:38:20Z\" (\"require-allowed-node-version\" OR \"DeployBlockedUnsupportedNodeVersion\")",
      "limit": 5,
      "result": "PERMISSION_DENIED: Permission denied for all log views"
    }
  ],
  "log_explorer_urls": [],
  "next_required_evidence": "Retrieve cluster and namespace labels from the alert, then the matching ArgoCD sync denial or Kyverno admission event. Resolve its image digest and NODE_VERSION against live policies, and inspect rollout replicas independently.",
  "access_blocker": "Automatic approval review rejected the outside-sandbox Grafana validation retry with 'approval request failed'; no substantive reason was provided.",
  "changes_made": false
}

## Evidence

### Related incidents
- [Staging Node gate and NoCache rebuild guidance — 10 Dec](https://gohighlevel.slack.com/archives/C07JM1DA9K3/p1796798305657469)
- [Concurrent Platform alert reports three blocked deployments — 10 Dec](https://gohighlevel.slack.com/archives/C037P99NQGP/p1796888477082389)
- [Concurrent Conversations production deployments and Node-upgrade coordination — 10 Dec](https://gohighlevel.slack.com/archives/C0CL7RPDKUH/p1796881522117789)
- [Earlier Kyverno webhook failure; subsequent deployment reported successful — 9 Dec](https://gohighlevel.slack.com/archives/C0CL7RPDKUH/p1796792620662289)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 782.9s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 9.7s | ✗ grafana: unknown |
| grafana-worker | worker | 46.7s | ✓ |
| kubectl-worker | worker | 61.7s | ✓ |
| log-explorer-worker | worker | 75.5s | ✓ |
| slack-worker | worker | 97.9s | ✓ |
| triage | worker | 20.3s | ✓ |
| triage_llm_ranking | decision | 62.7s | ✓ |
| deep_dive_pass_1 | worker | 117.9s | ✓ |
| follow_up_check | decision | 18.8s | ✓ |
| deep_dive_pass_2 | worker | 102.6s | ✓ |
| follow_up_check | decision | 38.4s | ✓ |
| deep_dive_pass_3 | worker | 88.3s | ✓ |
| cross_validation | worker | 42.5s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I8UFUYHA65HXL|#142886 Kyverno - DeployBlockedUnsupportedNodeVersion>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=403481799609638863&amp;alert_id=16650420208955894021|source>*) summary: Kyverno blocked 1 deploy(s) on an unapproved Node.js version workloads: description: Rejected at admission and will stay rejected until the image is rebuilt on an allowed Node.js version — 22.23.4, 24.22.1 or 26.12.1. Already-running Pods are untouched; only new and updated ones are gated. The allowlist lives in helm-overrides/&lt;cluster&gt;/kyverno-config-audit/custom-values.yaml. For an urgent rollback set validationFailureAction to Audit there and keep Git/Argo aligned. If `workloads` below is empty the background scan has no fail entry yet — the denied object's spec never landed, so read the name off the ArgoCD sync error or `kubectl -n &lt;resource_namespace&gt; get events --field-selector reason=PolicyViolation`. *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/I8UFUYHA65HXL|#142886 Kyverno - DeployBlockedUnsupportedNodeVersion>* via CRM-conversations (*<https://vmalert.platform.prd.msgsndr.net/vmalert/alert?group_id=403481799609638863&amp;alert_id=16650420208955894021|source>*) summary: Kyverno blocked 1 deploy(s) on an unapproved Node.js version workloads: description: Rejected at admission and will stay rejected until the image is rebuilt on an allowed Node.js version — 22.23.4, 24.22.1 or 26.12.1. Already-running Pods are untouched; only new and updated ones are gated. The allowlist lives in helm-overrides/&lt;cluster&gt;/kyverno-config-audit/custom-values.yaml. For an urgent rollback set validationFailureAction to Audit there and keep Git/Argo aligned. If `workloads` below is empty the background scan has no fail entry yet — the denied object's spec never landed, so read the name off the ArgoCD sync error or `kubectl -n &lt;resource_namespace&gt; get events --field-selector reason=PolicyViolation`.
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-10T07:53:49.687Z*