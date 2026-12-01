# Alert Investigation: PubSubUnackedMessages

**Investigation ID**: inv-2026-12-01-c65cc3ca
**Workload**: crm-conversations-bulk-email-async-events-sub
**Container**: crm-conversations-bulk-email-async-events-sub
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-01T15:18:25.770Z
**Status**: delivering

## Root Cause

**Summary**: A publish burst exceeding observed consumer throughput is the leading explanation. Continued acknowledgements and declining backlog argue against a sustained complete consumer outage. Campaign origin and any concurrent processing slowdown remain unverified, so the underlying root cause is unconfirmed.
**Confidence**: low
**Category**: suspected_publish_burst_exceeding_consumer_throughput

## Triage

**Primary Anomaly**: traffic_spike
**Details**: Publishing reached 622,361/min versus a preceding 54,000–85,000/min and 124,691 acknowledgements/min at 20:34:25 IST. Backlog peaked at 1,938,285 at 20:39:25 IST, then fell to 1,032,872 by 20:50:25 IST, still above the 1,000,000 threshold. Subscription-filtered metrics independently confirmed the reported 1,400,172 backlog. Recovery was underway; pod health, retry amplification and application errors remain unverified.
**Anomalous**: Yes
**Deep Dive Direction**: YES — Triage direction remains correct: the publish burst likely exceeded consumer throughput, but root cause is unconfirmed. Broad retry amplification is unlikely.

Need application/dependency error logs for 20:49–20:54 IST, campaign/tenant attribution, live HPA events and deployment history, plus readiness/throttling metrics to identify any processing slowdown. Recheck backlog and oldest-message age against baseline before declaring resolution.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Cloud Monitoring | Publishing reached 622,361/min against 124,691 acknowledgements/min at 20:34:25 IST. Backlog subsequently peaked at 1,938,285, supporting incoming volume exceeding observed processing throughput. | ✓ |
| Deep-dive Cloud Monitoring | Backlog fell to 230,574 by 20:58 IST; processing continued at approximately 196,000–248,000 acknowledgements/min. This supports recovery but uses the same underlying source, not independent corroboration. | ✓ |
| Grafana, Kubernetes and application logs | Authentication failures, permission denial, timeouts and empty metric vectors prevented independent validation of consumer health, application errors and deployment timing. | ✗ |

### Discrepancies
- The required two independent sources do not corroborate the causal chain; repeated Cloud Monitoring findings are not independent evidence.
- Sent/ack=1.009 argues against broad retry amplification during 20:50–20:56 IST only; it does not exclude retries at onset or individual poison messages.
- Missing nack series and unavailable logs do not establish zero nacks, errors, tenant skew or infrastructure impact.
- Recovery was incomplete at the latest supplied sample: backlog remained above the 876–1525 baseline and oldest-message age was 325 seconds.
- The diagnostic Log Explorer URL was not verified and targets an earlier window than the requested deep-dive logs.

## Deep Dive Findings

{
  "status": "partial_recovery",
  "workload": "crm-conversations-bulk-email-async-events-sub",
  "probableCause": "Publish burst exceeded observed consumer throughput. Campaign origin and any contributing processing slowdown remain unconfirmed.",
  "confidence": "medium",
  "recovery": {
    "backlog": 230574,
    "backlogTimestamp": "2026-12-01T20:58:00+05:30",
    "oldestMessageAgeSeconds": 325,
    "ageTimestamp": "2026-12-01T20:57:00+05:30",
    "baselineWindow": "2026-12-01 20:21–20:30 IST",
    "baselineBacklogRange": [876, 1525],
    "baselineAgeSecondsRange": [1, 178],
    "belowAlertThreshold": true,
    "nearBaseline": false,
    "resolved": false
  },
  "findings": {
    "retryAmplification": "Matching 60-second buckets around 20:50–20:56 IST yielded sent/ack=1.009. Broad retry amplification remains unlikely. nack_requests returned no series; this does not establish zero nacks.",
    "throughput": "Acknowledgements remained approximately 196,000–248,000/min in those buckets, supporting continued processing and draining.",
    "readinessAndThrottling": "Cloud Monitoring PromQL queries for readiness, CPU throttling and HPA replicas returned empty vectors. These checks remain unverified, not healthy.",
    "deploymentHistory": "Live deployment/HPA/ReplicaSet discovery timed out after 15 seconds. Local Git history cannot establish production rollout timing.",
    "configuration": "Local configuration specifies maxReplicas=450 and FLOW_CONTROL_MAX_MESSAGES=7. Actual active capacity and configuration remain unverified.",
    "applicationErrorsAndAttribution": "No ClickStack connector was available; the existing HyperDX session again returned Unauthorized. Error contents, dependency failures, tenant/campaign identities and individual redelivery loops remain unassessed."
  },
  "access": {
    "metrics": "Direct Cloud Monitoring API using existing gcloud authentication.",
    "logs": "HyperDX /api/sources returned Unauthorized. Earlier Cloud Logging denial was not retried.",
    "parallelChecks": "Both subagent launches failed; independent metric and Kubernetes checks ran concurrently through local tooling."
  },
  "logQueriesUsed": [],
  "requestedLogWindow": "2026-12-01 20:49–20:54 IST",
  "evidenceLogs": [],
  "logExplorerUrls": [],
  "remainingChecks": [
    "Authenticated ClickStack logs for conversations-bulk-internal-async-api to classify errors and identify campaign/tenant origin.",
    "Accessible live HPA events, rollout history, readiness and CPU-throttling telemetry.",
    "Further backlog and oldest-message-age samples confirming sustained return near baseline."
  ]
}

## Evidence

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.labels.container_name%3D%22conversations-bulk-internal-async%22%0Aseverity%3E%3DERROR%0AjsonPayload.message%3D~%22DEADLINE_EXCEEDED%7CECONNREFUSED%7Ctimeout%7CError%7Cfailed%22;timeRange=2026-12-01T15%3A00%3A00Z%2F2026-12-01T15%3A10%3A00Z?project=highlevel-backend)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 12

**Total worker time**: 791.0s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 121.5s | ✗ grafana: expired |
| grafana-worker | worker | 59.8s | ✓ |
| kubectl-worker | worker | 103.6s | ✓ |
| log-explorer-worker | worker | 69.7s | ✓ |
| triage | worker | 14.5s | ✓ |
| triage_llm_ranking | decision | 35.3s | ✓ |
| deep_dive_pass_1 | worker | 116.9s | ✓ |
| follow_up_check | decision | 13.0s | ✓ |
| deep_dive_pass_2 | worker | 117.4s | ✓ |
| follow_up_check | decision | 11.7s | ✓ |
| deep_dive_pass_3 | worker | 105.9s | ✓ |
| cross_validation | worker | 21.6s | ✓ |

## Alert Context

```
||*<https://prod.grafana.leadconnectorhq.com/a/grafana-oncall-app/alert-groups/IJIPDUBZ6LJTZ|#141439 Pubsub Unacked Messages above 1million >* via CRM-conversations (*<https://prod.grafana.leadconnectorhq.com/alerting/grafana/afbf342d-1b2a-40c7-8344-621ddb6a4ba4/view?orgId=1|source>*) AlertValues: Doc for this alert: <http://platform.docs/alerts/pubsub-unacked-messages/> Hey, looks like the Unacked messages in the below subscription has gone above the configured threshold. :chart_with_upwards_trend: Subscription: crm-conversations-bulk-email-async-events-sub Unacked Messages: 1400172 GCP Link: <https://console.cloud.google.com/cloudpubsub/subscription/detail/crm-conversations-bulk-email-async-events-sub?project=highlevel-backend> *<https://prod.grafana.leadconnectorhq.com/a/grafana-oncall-app/alert-groups/IJIPDUBZ6LJTZ|#141439 Pubsub Unacked Messages above 1million >* via CRM-conversations (*<https://prod.grafana.leadconnectorhq.com/alerting/grafana/afbf342d-1b2a-40c7-8344-621ddb6a4ba4/view?orgId=1|source>*) AlertValues: Doc for this alert: <http://platform.docs/alerts/pubsub-unacked-messages/> Hey, looks like the Unacked messages in the below subscription has gone above the configured threshold. :chart_with_upwards_trend: Subscription: crm-conversations-bulk-email-async-events-sub Unacked Messages: 1400172 GCP Link: <https://console.cloud.google.com/cloudpubsub/subscription/detail/crm-conversations-bulk-email-async-events-sub?project=highlevel-backend>
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-01T15:30:02.794Z*