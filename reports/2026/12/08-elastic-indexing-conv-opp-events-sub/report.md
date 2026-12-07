# Alert Investigation: PubSubUnackedMessages

**Investigation ID**: inv-2026-12-07-64c9e40c
**Workload**: elastic-indexing-conv-opp-events-sub
**Container**: elastic-indexing-conv-opp-events-sub
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-07T18:52:35.483Z
**Status**: delivering

## Root Cause

**Summary**: Confirmed transient processing or acknowledgement delay despite scaled consumers, followed by recovery. The underlying trigger remains unconfirmed. Window-wide sent/ack totals near 1 argue against broad retry amplification but do not exclude brief retry episodes. Worker batch-stage logs and correlated Redis/Elasticsearch client latency are needed to distinguish processing delays from acknowledgement-path failures.
**Confidence**: low
**Category**: processing_or_acknowledgement_delay_unconfirmed

## Triage

**Primary Anomaly**: none
**Details**: Confirmed throughput collapse: acknowledgements fell 95.7%, from 24,719/min to 1,051/min at 23:01–23:06 IST on Dec 7. Backlog peaked at 312,941 at 00:24 IST Dec 8 and recovered to 295 by 00:36 IST. This anomaly falls outside the listed CPU/memory/traffic/error categories. Window-wide sent/ack ratio was approximately 1; current healthy pods do not establish incident-time health. No historical RCA is a confirmed match.
**Anomalous**: Yes
**Deep Dive Direction**: YES — The triage direction remains correct: processing/acknowledgement delays, with Redis watermark operations a plausible but unconfirmed contributor.

Need incident-time worker logs, batch-stage timings, client-side Redis and Elasticsearch latency, deployed image-to-source mapping, and exactly-once configuration/acknowledgement evidence. Redis saturation alone does not explain the collapse, since it persisted after throughput recovered.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Cloud Monitoring: Pub/Sub | Acknowledgements fell 95.7%, from 24,719/min to 1,051/min at 00:01–00:06 IST December 8. Median acknowledgement latency rose from 1.37s to 128.57s and later 167.83s. Backlog peaked at 312,941 and recovered to 295 by 00:36 IST. | ✓ |
| Cloud Monitoring: incident-time containers | Consumers scaled from 4 to 20 with zero recorded restart increments; maximum CPU was 0.331 cores and memory 270.3 MiB per container. This argues against crashes or sustained resource exhaustion. | ✓ |
| Kubernetes | Configured limits were 1.1 CPU cores and 563 MiB; latest recorded rollout was December 5. Current healthy pods support recovery but cannot independently establish the incident's cause. | ✓ |
| Local source inspection | Redis watermark operations and Elasticsearch searches/bulk updates can delay batch completion. Neither incident-time dependency latency nor deployed-image parity was verified, so this does not corroborate a specific cause. | ✗ |

### Discrepancies
- Triage timestamps are one hour early: 18:31–18:36 UTC is 00:01–00:06 IST December 8.
- Repeated queries of Cloud Monitoring are not independent corroboration of the underlying cause; no dependency-specific causal chain meets the two-source requirement.
- Redis saturation reportedly persisted after recovery, weakening saturation alone as the explanation.
- High acknowledgement latency differs from the documented low-latency delivery-ceiling signature; stream suspension also persisted during recovery. Exactly-once failure remains unproven.
- Log access failed; no retrieved entries establish warning content, retry identities or failing batch stages. Missing error series and untested skew/cross-container checks do not establish absence.

## Deep Dive Findings

{
  "status": "partial",
  "workload": "elastic-indexing-conv-opp-events-sub",
  "worker": "crm-conversations-opportunity-sync-worker",
  "summary": "Incident-time metrics confirm long acknowledgement delays despite healthy, scaled consumers. Redis remains plausible but unproven; stream suspension does not independently establish an exactly-once delivery failure.",
  "rootCause": {
    "category": "processing_or_acknowledgement_delay",
    "confirmed": false,
    "underlyingCauseConfidence": "low"
  },
  "newFindings": {
    "timelineCorrection": "The supplied 18:31–18:36 UTC measurements correspond to 00:01–00:06 IST on December 8, not 23:01–23:06 IST on December 7.",
    "incidentPodHealth": {
      "source": "Fresh Cloud Monitoring queries using local gcloud authentication",
      "windowIST": "2026-12-07 23:55–2026-12-08 00:40",
      "restartIncrements": 0,
      "observedContainerCount": "4 at 00:01; 20 by 00:10",
      "maximumPerContainerCPU": "0.331 cores",
      "maximumPerContainerMemory": "270.3 MiB",
      "finding": "No recorded crash loop or sustained CPU/memory exhaustion. Scaling reached the configured maximum while throughput remained depressed."
    },
    "acknowledgementLatency": {
      "metric": "ack_latencies, ALIGN_PERCENTILE_50",
      "valuesIST": {
        "00:01": "1.37 seconds",
        "00:06": "128.57 seconds",
        "00:15": "167.83 seconds",
        "00:27": "2.05 seconds"
      },
      "interpretation": "Delay accumulated between delivery and receipt of acknowledgement requests. This does not identify which batch stage or client operation was waiting."
    },
    "streamSuspension": {
      "status": "suspended_max_outstanding_messages_exceeded",
      "observationsIST": {
        "00:06": "20 suspended; 0 healthy-status streams",
        "00:15": "100 suspended; 0 healthy-status streams",
        "00:27": "94 suspended; 4 healthy-status streams"
      },
      "caveat": "Counts use independent one-minute maxima. Suspension persisted during the 88,829 acknowledgements/min recovery point, so suspension alone does not explain throughput."
    },
    "exactlyOnce": {
      "currentConfiguration": true,
      "serverAckDeadlineSeconds": 600,
      "incidentConfigurationVerified": false,
      "warningEvidence": "Returned modack/unavailable warning points were zero; coverage was incomplete.",
      "interpretation": "Current configuration permits the known exactly-once failure mechanism, but this incident lacks direct acknowledgement-error evidence."
    },
    "sourceInspection": {
      "watermarkPath": "Local source awaits per-message Redis GET/EVAL operations sequentially; configured command timeout defaults to 3000 ms.",
      "elasticsearchPath": "Conversation searches run concurrently before the bulk update; either stage could delay batch completion.",
      "instrumentationGap": "Local worker records total batch processing time and failure stage, but no successful per-stage durations.",
      "deploymentParity": "Image-to-source mapping remains unverified; these are source-level candidates, not proven deployed behavior."
    }
  },
  "disconfirmingEvidence": [
    "Redis saturation persisted after recovery, as reported in the previous pass; saturation alone is insufficient.",
    "High acknowledgement latency differs from the low, flat latency signature of the documented delivery-ceiling case.",
    "Streaming-pull responses remained nonzero, arguing against complete silent subscriber death.",
    "Expired acknowledgement deadlines were zero during the initial collapse; incident-time restart increments were also zero."
  ],
  "logQueriesUsed": [
    {
      "source": "HyperDX CLI",
      "request": "GET /api/sources",
      "result": "Timed out after 30 seconds before worker-log queries could execute."
    }
  ],
  "metricQueriesUsed": {
    "windowUTC": "2026-12-07T18:25:00Z/2026-12-07T19:10:00Z",
    "subscriptionMetrics": [
      "sent_message_count, ack_message_count, nack_requests",
      "ack_latencies: ALIGN_PERCENTILE_50",
      "open_streaming_pulls: ALIGN_MAX, separated by status",
      "streaming_pull_response_count, expired_ack_deadlines_count",
      "exactly_once_warning_count"
    ],
    "containerMetrics": [
      "restart_count: ALIGN_DELTA",
      "uptime: ALIGN_MIN",
      "cpu/core_usage_time: ALIGN_RATE",
      "memory/used_bytes: non-evictable, ALIGN_MAX"
    ]
  },
  "evidenceLogs": [],
  "logExplorerUrls": [],
  "remainingEvidence": [
    "Worker warnings, errors and delivery attempts around 00:02–00:08 IST; log access prevented testing retry loops.",
    "Client-side Redis and Elasticsearch latency correlated with batch durations through recovery.",
    "Deployed image-to-commit mapping and incident-time subscription configuration."
  ],
  "nextAction": "Restore read-only ClickStack access and retrieve the mapped worker's warning/error groups plus batch timings before choosing a dependency-specific mitigation.",
  "accessLimitations": "Grafana login refresh and metadata requests timed out. Required parallel subagents could not start because the executor thread context was unavailable; independent metric checks ran concurrently instead.",
  "approvalBlock": "The read-only HyperDX retry outside the sandbox was rejected with 'approval request failed'; no further reason was supplied.",
  "productionChanges": false,
  "messagesPosted": false
}

## Evidence

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.type%3D%22k8s_container%22%0Aresource.labels.container_name%3D%22crm-conversations-opportunity-sync-worker%22%0Aseverity%3E%3DWARNING%0AjsonPayload.message%3D~%22SLOW_EVENT%7CBatch%20failed%7CECONNREFUSED%7CDEADLINE_EXCEEDED%7Ctimeout%7CdeliveryAttempt%22;timeRange=2026-12-07T18%3A27%3A00Z%2F2026-12-07T18%3A38%3A00Z?project=highlevel-backend)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 12

**Total worker time**: 1398.2s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 39.3s | ✗ grafana: unknown |
| grafana-worker | worker | 253.6s | ✓ |
| kubectl-worker | worker | 237.4s | ✓ |
| log-explorer-worker | worker | 117.8s | ✓ |
| triage | worker | 19.5s | ✓ |
| triage_llm_ranking | decision | 39.9s | ✓ |
| deep_dive_pass_1 | worker | 217.4s | ✓ |
| follow_up_check | decision | 14.6s | ✓ |
| deep_dive_pass_2 | worker | 241.7s | ✓ |
| follow_up_check | decision | 16.9s | ✓ |
| deep_dive_pass_3 | worker | 173.1s | ✓ |
| cross_validation | worker | 27.1s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/II2FEKMSIGYE7|#142411 Pubsub Unacked Messages above 100k >* via CRM-conversations (*<https://grafana.platform.prd.msgsndr.net/alerting/grafana/b63a12ea-5e7b-408b-9ef0-508df18f736d/view?orgId=1|source>*) AlertValues: Doc for this alert: <http://platform.docs/alerts/pubsub-unacked-messages/> Hey, looks like the Unacked messages in the below subscription has gone above the configured threshold. :chart_with_upwards_trend: Subscription: elastic-indexing-conv-opp-events-sub Unacked Messages: 277935 GCP Link: <https://console.cloud.google.com/cloudpubsub/subscription/detail/elastic-indexing-conv-opp-events-sub?project=highlevel-backend> *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/II2FEKMSIGYE7|#142411 Pubsub Unacked Messages above 100k >* via CRM-conversations (*<https://grafana.platform.prd.msgsndr.net/alerting/grafana/b63a12ea-5e7b-408b-9ef0-508df18f736d/view?orgId=1|source>*) AlertValues: Doc for this alert: <http://platform.docs/alerts/pubsub-unacked-messages/> Hey, looks like the Unacked messages in the below subscription has gone above the configured threshold. :chart_with_upwards_trend: Subscription: elastic-indexing-conv-opp-events-sub Unacked Messages: 277935 GCP Link: <https://console.cloud.google.com/cloudpubsub/subscription/detail/elastic-indexing-conv-opp-events-sub?project=highlevel-backend>
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-07T23:18:39.988Z*