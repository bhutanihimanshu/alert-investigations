# Alert Investigation: PubSubUnackedMessages

**Investigation ID**: inv-2026-12-27-801dee9c
**Workload**: conversations-elastic-upstream-throttled-events-sub
**Container**: conversations-elastic-upstream-throttled-events-sub
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-26T04:52:44.093Z
**Status**: delivering

## Root Cause

**Summary**: Incoming messages exceeded observed delivery and acknowledgement throughput, accumulating a backlog that drained after inflow declined. An intentional overflow capacity cap is plausible, but its incident-time contribution remains unverified. Stable acknowledgement latency and near-equal deliveries and acknowledgements weaken retry-storm and broad processing-stall hypotheses. The underlying trigger and throughput constraint remain unresolved.
**Confidence**: low
**Category**: inflow_exceeded_observed_throughput

## Triage

**Primary Anomaly**: traffic_spike
**Details**: Layer 1 reports publishing up to 207,098 messages/min versus 70,000–78,000 acknowledgements/min. Backlog peaked at 6,162,953 and reached zero by December 26, 12:31 IST. The threshold breach is confirmed; the notification's exact value and deviation from normal traffic are unverified. Candidate 7 is a partial pattern match, but healthy consumers and HPA-driven recovery are not established.
**Anomalous**: Yes
**Deep Dive Direction**: YES — the triage direction remains correct: inflow exceeded observed consumer throughput, and lower inflow drove recovery. Flow-control suspension is confirmed, but why throughput was constrained remains unresolved.

Need incident-time worker logs, tenant-level publisher/batch and throttle records, replica/resource metrics, deployed image and routing overrides, dependency latency/errors, and intervention history.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Cloud Monitoring | Publishing peaked at 207,098 messages/min versus 70,000–78,000 acknowledgements/min. Backlog peaked at 6,162,953 and drained by December 26, 12:31 IST as inflow fell. This supports an inflow-throughput imbalance. | ✓ |
| Source configuration | The throttled deployment intentionally limits overflow processing, with maximum replicas 5 and flow control 80. This supports a capacity-cap hypothesis, but incident-time deployment settings were not verified. | ✓ |
| Pub/Sub delivery and acknowledgement metrics | Delivery/ack ratio was 0.9996 across approximately 9.9 million messages, with stable median acknowledgement latency. This argues against dominant retry amplification or a sustained processing stall; these metrics share the Cloud Monitoring source. | ✓ |
| Grafana, Kubernetes and application logs | Access failures prevented independent confirmation of pod health, deployed configuration, dependency performance, publisher identity and interventions. | ✗ |

### Discrepancies
- The observed imbalance is established, but two independent sources do not confirm what triggered excess inflow or constrained throughput.
- The notification value 2,710,326 was not reproduced; Cloud Monitoring showed 2,173,724 at 10:22 IST. The threshold breach is confirmed.
- Publishing exceeded throughput, but a traffic spike relative to a historical baseline was not verified.
- Flow-control suspension does not distinguish intentional consumer limits from a server-side delivery constraint. HPA-driven recovery is unproven.
- Missing nack series and inaccessible logs do not establish zero failures. The supplied Log Explorer URL incorrectly uses the subscription name as the container and is not evidence.

## Deep Dive Findings

{
  "status": "partial",
  "workload": "conversations-elastic-upstream-throttled-events-sub",
  "rootCause": {
    "category": "inflow_exceeded_observed_throughput",
    "confidence": "medium",
    "summary": "Publishing exceeded sustained delivery and acknowledgement throughput. Lower inflow explains recovery. This pass found evidence against large-scale retry amplification, but the throughput constraint remains unresolved."
  },
  "newEvidence": {
    "source": "Cloud Monitoring REST API, existing gcloud authentication",
    "window": "2026-12-26 10:00–12:15 IST",
    "deliveredMessages": 9908854,
    "acknowledgedMessages": 9912410,
    "deliveryToAckRatio": 0.9996,
    "meanAcknowledgementsPerMinute": 73425.26,
    "ackLatency": {
      "meanOfMinuteP50Milliseconds": 1198.41,
      "maximumMinuteP50Milliseconds": 1265.98,
      "meanOfMinuteP99Milliseconds": 5773.48,
      "maximumMinuteP99Milliseconds": 8461.54,
      "definition": "Time from Pub/Sub sending a message to receiving its acknowledgement; excludes time waiting for delivery."
    },
    "expiredAckDeadlines": {
      "observedTotal": 400,
      "returnedMinutePoints": 34,
      "caveat": "Missing minute points were not treated as measured zeros."
    },
    "nacksAndExactlyOnceWarnings": "Both queries returned no series; neither establishes zero.",
    "interpretation": "Delivery approximately equalled acknowledgements across 9.9 million messages, with stable median acknowledgement latency. These measurements argue against retry amplification or prolonged processing stalls as the dominant explanation. They do not establish spare consumer capacity or a server-side fault."
  },
  "sourceEvidence": {
    "revision": "2fdc840ab2af1c9a373d3f8a4e1df0565747553a",
    "deployedRevisionVerified": false,
    "configuration": {
      "deployment": "conversations-elastic-upstream-sync-throttled",
      "minimumReplicas": 1,
      "maximumReplicas": 5,
      "flowControl": 80,
      "cpuRequest": "250m",
      "memoryRequestRaw": 1024,
      "intent": "The configuration explicitly caps the overflow lane to bound Elasticsearch writes from noisy locations."
    },
    "dependencies": "Contact processing reads contact data, queries Firestore conversations and updates Elasticsearch. Participant processing reads Firestore and updates Elasticsearch. These dependencies are verified in source, but incident-time latency and failures remain unavailable.",
    "recentChanges": [
      {
        "commit": "b7a642c5968",
        "date": "2026-12-23",
        "change": "Added contact-field indexing to the upstream worker, PR #41368."
      },
      {
        "commit": "16021949463",
        "date": "2026-12-22",
        "change": "Added conversation-participant indexing, PR #41323."
      }
    ],
    "causationCaveat": "Commit dates do not establish deployment dates. Neither change is proven to have triggered this incident."
  },
  "hypothesisAssessment": {
    "retryAmplification": "Evidence against a dominant contribution: delivery/ack ratio approximately 1 and only 400 observed expired deadlines.",
    "consumerProcessingStall": "A sustained broad stall is inconsistent with continuous acknowledgements and stable median latency; individual failures remain possible.",
    "intentionalCapacityCap": "Supported by source configuration, but actual replicas, CPU use and deployed settings are unverified.",
    "serverSideDeliveryCeiling": "Still possible given previously observed stream suspension; suspension alone does not prove this mechanism.",
    "hpaDrivenRecovery": "Not established; prior measurements showed similar acknowledgement throughput during growth and drainage."
  },
  "logs": {
    "status": "blocked",
    "accessPath": "Existing Grafana CLI using saved browser authentication",
    "currentValidation": "GET /api/org returned HTTP 401; automatic recovery could not read Chrome cookies.",
    "queriesUsed": [],
    "pendingHistogramQuery": "SELECT toStartOfMinute(timestamp) AS minute, log_level, count() AS entries FROM prod_logs.fluentLogsNewWorkersCluster WHERE timestamp >= '2026-12-26 04:15:00' AND timestamp < '2026-12-26 05:45:00' AND deployment_name IN ('conversations-elastic-upstream-sync','conversations-elastic-upstream-sync-throttled') GROUP BY minute, log_level ORDER BY minute",
    "evidenceLogs": [],
    "logExplorerUrls": []
  },
  "limitations": [
    "Incident replicas, restarts, resource utilization, image and interventions remain unverified.",
    "Tenant-level throttle records and publisher batches remain inaccessible.",
    "No deliveryAttempt or dependency-error log evidence was retrieved; missing logs do not rule out retries.",
    "Both required parallel agent launches failed with thread-store errors.",
    "The exact notification value and deviation from normal publishing remain unverified."
  ],
  "nextAction": "Restore accessible Grafana authentication, then query historical pod metrics, worker logs and crm-conversations-es-monitoring-by-location-2026.12.26 for tenant attribution and capacity evidence.",
  "productionChangesMade": false,
  "messagesPosted": false
}

## Evidence

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.type%3D%22k8s_container%22%0Aresource.labels.container_name%3D%22conversations-elastic-upstream-throttled-events-sub%22%0Aseverity%3E%3DERROR%0AjsonPayload.message%3D~%22ECONNREFUSED%7CDEADLINE_EXCEEDED%7Ctimeout%7Cerror%7CError%22;timeRange=2026-12-26T04%3A47%3A00Z%2F2026-12-26T04%3A57%3A00Z?project=highlevel-backend)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 12

**Total worker time**: 998.0s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 123.6s | ✗ grafana: expired |
| grafana-worker | worker | 23.8s | ✓ |
| kubectl-worker | worker | 125.0s | ✓ |
| log-explorer-worker | worker | 144.8s | ✓ |
| triage | worker | 13.9s | ✓ |
| triage_llm_ranking | decision | 37.1s | ✓ |
| deep_dive_pass_1 | worker | 246.9s | ✓ |
| follow_up_check | decision | 10.2s | ✓ |
| deep_dive_pass_2 | worker | 117.7s | ✓ |
| follow_up_check | decision | 12.5s | ✓ |
| deep_dive_pass_3 | worker | 122.0s | ✓ |
| cross_validation | worker | 20.4s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IGEXTJP8B7FPM|#144689 Pubsub Unacked Messages above 1million >* via CRM-conversations (*<https://grafana.platform.prd.msgsndr.net/alerting/grafana/afbf342d-1b2a-40c7-8344-621ddb6a4ba4/view?orgId=1|source>*) AlertValues: Doc for this alert: http://platform.docs/alerts/pubsub-unacked-messages/ Hey, looks like the Unacked messages in the below subscription has gone above the configured threshold. :chart_with_upwards_trend: Subscription: conversations-elastic-upstream-throttled-events-sub Unacked Messages: 2710326 GCP Link: https://console.cloud.google.com/cloudpubsub/subscription/detail/conversations-elastic-upstream-throttled-events-sub?project=highlevel-backend :package: Showing the last alert only out of 4 total. Visit <https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IGEXTJP8B7FPM|the plugin page> to see them all. *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IGEXTJP8B7FPM|#144689 Pubsub Unacked Messages above 1million >* via CRM-conversations (*<https://grafana.platform.prd.msgsndr.net/alerting/grafana/afbf342d-1b2a-40c7-8344-621ddb6a4ba4/view?orgId=1|source>*) AlertValues: Doc for this alert: <http://platform.docs/alerts/pubsub-unacked-messages/> Hey, looks like the Unacked messages in the below subscription has gone above the configured threshold. :chart_with_upwards_trend: Subscription: conversations-elastic-upstream-throttled-events-sub Unacked Messages: 2710326 GCP Link: <https://console.cloud.google.com/cloudpubsub/subscription/detail/conversations-elastic-upstream-throttled-events-sub?project=highlevel-backend> :package: Showing the last alert only out of 4 total. Visit <https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IGEXTJP8B7FPM|the plugin page> to see them all.
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-27T23:01:16.815Z*