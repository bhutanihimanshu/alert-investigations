# Alert Investigation: PubSubUnackedMessages

**Investigation ID**: inv-2026-12-01-acd6210a
**Workload**: crm-conversations-bulk-email-async-events-sub
**Container**: crm-conversations-bulk-email-async-events-sub
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-11-30T14:18:24.531Z
**Status**: delivering

## Root Cause

**Summary**: A publish burst exceeded acknowledgement throughput, producing a confirmed backlog that subsequently drained. Why throughput was insufficient is unresolved. Large expiry-driven retry amplification and a sustained total consumer outage are disfavored by the metrics. Correlate incident-window readiness, consumer processing/callback durations and publisher identities before selecting a mitigation.
**Confidence**: low
**Category**: publish_burst_throughput_imbalance_underlying_cause_unresolved

## Triage

**Primary Anomaly**: traffic_spike
**Details**: On November 30 at 19:34 IST, publishing reached 625,234 messages/min versus 128,608 acknowledgements/min. Backlog peaked at 1,685,178 at 19:39 IST, dropped below the one-million threshold at 19:57, and reached 1,746 by 20:17. Acknowledgements continued throughout. This resembles the same subscription's historical burst-driven backlogs, but historical scaling lag and absence of retries are not established for this incident. The healthy, HPA-capped 450-pod snapshot was taken approximately 10 hours later.
**Anomalous**: Yes
**Deep Dive Direction**: YES — The burst-versus-throughput triage direction remains correct, but capacity alone is unproven; prompt scaling argues against scaling lag.

Need incident-window publisher logs with campaign/schedule IDs, classified consumer errors and processing/callback durations, readiness/HPA events, and deployed middleware/flow-control configuration. Focus on November 30, 19:30–19:40 and 19:55–20:10 IST. Log access is currently blocked by HTTP 401.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Cloud Monitoring — Layer 1 | Publishing reached 625,234/min versus 128,608 acknowledgements/min at 19:34 IST. Backlog peaked at 1,685,178 at 19:39 and recovered to 1,746 by 20:17. | ✓ |
| Cloud Monitoring — deep dive | Sent-to-ack ratios of 1.045 and 1.003, with 17 and 24 expired deadlines, argue against substantial expiry-driven retry amplification. Continued acknowledgements contradict a sustained total consumer outage. These measurements share Layer 1's backend and are not independent corroboration. | ✓ |
| Kubernetes | Retained revision 148 confirms the subscription mapping and FLOW_CONTROL_MAX_MESSAGES=7. The healthy 450-pod snapshot was approximately 10 hours later and cannot establish incident-window capacity or readiness. | ✗ |
| Application logs and Grafana | Authentication failures prevented independent verification of processing latency, publisher identity, consumer errors and incident resource pressure. | ✗ |

### Discrepancies
- Two independent sources do not establish the causal chain; repeated Cloud Monitoring measurements are one source.
- The publish-versus-ack imbalance is verified, but capacity exhaustion, scaling lag and callback slot blocking remain hypotheses.
- Missing nack and dead-letter series are not confirmed zeros; individual retries remain possible.
- Unavailable logs do not rule out processing failures or infrastructure issues. The supplied Log Explorer link is unverified.
- Campaign attribution, incident readiness and deployed middleware version remain unresolved.

## Deep Dive Findings

{
  "status": "partial",
  "workload": "crm-conversations-bulk-email-async-events-sub",
  "rootCause": {
    "confidence": "low",
    "summary": "The publish burst exceeded acknowledgement throughput. New measurements argue against substantial retry amplification, but do not establish why throughput was insufficient. Campaign attribution, processing/callback latency and incident readiness remain unresolved."
  },
  "newFindings": [
    {
      "finding": "Large expiry-driven retry amplification is unlikely in both requested windows.",
      "windowsIST": [
        {
          "window": "2026-11-30 19:30–19:40",
          "sent": 1888698,
          "acknowledged": 1807426,
          "sentToAckRatio": 1.045,
          "expiredAckDeadlines": 17
        },
        {
          "window": "2026-11-30 19:55–20:10",
          "sent": 3052315,
          "acknowledged": 3042917,
          "sentToAckRatio": 1.003,
          "expiredAckDeadlines": 24
        }
      ],
      "limitation": "Window totals cannot exclude individual retries. Nack and dead-letter metrics returned no series, not confirmed zeros."
    },
    {
      "finding": "Throughput increased during backlog formation; a later dip warrants log correlation.",
      "evidence": "Acknowledgements rose from 74,615/min at 19:31 to 273,261/min at 19:40 IST. At 20:06, acknowledgements were 110,906/min, deliveries 98,811/min and expired deadlines zero.",
      "interpretation": "This does not support a sustained consumer outage. The 20:06 dip alone cannot distinguish reduced delivery from processing slowdown."
    },
    {
      "finding": "Flow-control configuration is now verified against the retained production ReplicaSet.",
      "evidence": {
        "replicaSet": "conversations-bulk-internal-async-api-64d766567d",
        "revision": 148,
        "createdAtIST": "2026-11-30 14:44:40",
        "imageDigest": "sha256:554c01a424171cb62d51753f8db53cae40d60e048d31b9603c98c4a96a30ceab",
        "FLOW_CONTROL_MAX_MESSAGES": "7",
        "ACK_DEADLINE": "180",
        "PUB_SUB_MODE": "true",
        "SUBSCRIPTION_NAME": "crm-conversations-bulk-email-async-events-sub"
      },
      "limitation": "The deployed middleware version remains unverified. Local middleware 1.11.0 applies maxMessages and awaits callback delivery before acknowledgement; this is a possible slot-occupancy mechanism, not proven incident causation."
    },
    {
      "finding": "Available Kubernetes events do not reconstruct incident-window readiness or scaling.",
      "evidence": "Returned deployment events cover December 1 at 05:33 and 05:46 IST. HPA events contain aggregated first/last occurrence timestamps rather than the required November 30 scaling timeline.",
      "limitation": "Readiness probe configuration is available, but historical readiness outcomes are not. The later HPA snapshot cannot establish incident capacity."
    }
  ],
  "logQueriesUsed": [
    {
      "backend": "HyperDX",
      "request": "GET /api/sources",
      "authentication": "Saved session",
      "result": "HTTP 401 Unauthorized; no publisher or consumer log query executed."
    }
  ],
  "metricQueriesUsed": {
    "backend": "Cloud Monitoring REST API using local gcloud authentication",
    "subscription": "crm-conversations-bulk-email-async-events-sub",
    "windowsUTC": [
      "2026-11-30T14:00:00Z/2026-11-30T14:10:00Z",
      "2026-11-30T14:25:00Z/2026-11-30T14:40:00Z"
    ],
    "metrics": [
      "sent_message_count",
      "ack_message_count",
      "nack_requests",
      "expired_ack_deadlines_count",
      "dead_letter_message_count"
    ],
    "alignment": "60 seconds, ALIGN_SUM"
  },
  "evidenceLogs": [],
  "logExplorerUrls": [],
  "remainingEvidenceNeeded": [
    "Authenticated ClickStack access for publisher campaign, schedule and bulkReqId attribution.",
    "Consumer errors classified by parsing, processing and callback paths, with processing/callback durations.",
    "Incident-window ready replicas and HPA history.",
    "Middleware package version from the deployed image or build provenance."
  ],
  "executionLimitations": "No ClickStack connector or native browser tool was available. Both requested subagent launches failed; independent checks were batched directly.",
  "nextAction": "Restore ClickStack read access and correlate classified consumer failures and publisher identities in the two requested windows before attributing the backlog to capacity alone."
}

## Evidence

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.labels.container_name%3D%22conversations-bulk-internal-async%22%0Aseverity%3E%3DERROR%0AjsonPayload.message%3D~%22DEADLINE_EXCEEDED%7CECONNREFUSED%7Ctimeout%7Cfailed%7CFailed%22;timeRange=2026-11-30T14%3A00%3A00Z%2F2026-11-30T14%3A14%3A00Z?project=highlevel-backend)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 12

**Total worker time**: 1073.4s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 127.2s | ✗ grafana: expired |
| grafana-worker | worker | 33.6s | ✓ |
| kubectl-worker | worker | 151.7s | ✓ |
| log-explorer-worker | worker | 168.5s | ✓ |
| triage | worker | 13.6s | ✓ |
| triage_llm_ranking | decision | 33.6s | ✓ |
| deep_dive_pass_1 | worker | 266.9s | ✓ |
| follow_up_check | decision | 11.4s | ✓ |
| deep_dive_pass_2 | worker | 72.2s | ✓ |
| follow_up_check | decision | 12.3s | ✓ |
| deep_dive_pass_3 | worker | 163.7s | ✓ |
| cross_validation | worker | 18.8s | ✓ |

## Alert Context

```
||*<https://prod.grafana.leadconnectorhq.com/a/grafana-oncall-app/alert-groups/IYR1SYM6MINQ5|#141276 Pubsub Unacked Messages above 1million >* via CRM-conversations (*<https://prod.grafana.leadconnectorhq.com/alerting/grafana/afbf342d-1b2a-40c7-8344-621ddb6a4ba4/view?orgId=1|source>*) AlertValues: Doc for this alert: http://platform.docs/alerts/pubsub-unacked-messages/ Hey, looks like the Unacked messages in the below subscription has gone above the configured threshold. :chart_with_upwards_trend: Subscription: crm-conversations-bulk-email-async-events-sub Unacked Messages: 1489131 GCP Link: https://console.cloud.google.com/cloudpubsub/subscription/detail/crm-conversations-bulk-email-async-events-sub?project=highlevel-backend :package: Showing the last alert only out of 5 total. Visit <https://prod.grafana.leadconnectorhq.com/a/grafana-oncall-app/alert-groups/IYR1SYM6MINQ5|the plugin page> to see them all. *<https://prod.grafana.leadconnectorhq.com/a/grafana-oncall-app/alert-groups/IYR1SYM6MINQ5|#141276 Pubsub Unacked Messages above 1million >* via CRM-conversations (*<https://prod.grafana.leadconnectorhq.com/alerting/grafana/afbf342d-1b2a-40c7-8344-621ddb6a4ba4/view?orgId=1|source>*) AlertValues: Doc for this alert: <http://platform.docs/alerts/pubsub-unacked-messages/> Hey, looks like the Unacked messages in the below subscription has gone above the configured threshold. :chart_with_upwards_trend: Subscription: crm-conversations-bulk-email-async-events-sub Unacked Messages: 1489131 GCP Link: <https://console.cloud.google.com/cloudpubsub/subscription/detail/crm-conversations-bulk-email-async-events-sub?project=highlevel-backend> :package: Showing the last alert only out of 5 total. Visit <https://prod.grafana.leadconnectorhq.com/a/grafana-oncall-app/alert-groups/IYR1SYM6MINQ5|the plugin page> to see them all.
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-01T00:20:14.052Z*