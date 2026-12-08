# Alert Investigation: PubSubUnackedMessages

**Investigation ID**: inv-2026-12-08-ba373a06
**Workload**: elastic-indexing-conv-opp-events-sub
**Container**: elastic-indexing-conv-opp-events-sub
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-07T18:52:35.483Z
**Status**: delivering

## Root Cause

**Summary**: A temporary acknowledgement-delay bottleneck coincided with outstanding-message flow-control suspension and backlog growth despite consumer scaling. Recovery occurred by 00:35 IST. The initiating processing or acknowledgement-stage failure remains unresolved; Redis and awaited telemetry are hypotheses, not confirmed causes.
**Confidence**: low
**Category**: unresolved_acknowledgement_delay

## Triage

**Primary Anomaly**: none
**Details**: Confirmed backlog and throughput anomaly outside the listed categories: acknowledgements fell 95.6%, from 23,793/min to 1,051/min. Backlog reached 277,935, peaked at 312,941 at 00:24 IST on December 8, and drained to 284 by 00:35. No historical RCA is confirmed: publish surge, dependency saturation, retry amplification and active-cluster pod health remain unverified. Zero pods in the older cluster does not establish missing consumers.
**Anomalous**: Yes
**Deep Dive Direction**: YES — triage direction remains correct: processing/acknowledgement delays causing outstanding-message flow-control suspension. Redis background-save activity is a stronger suspect, not a confirmed cause.

Need worker error/retry logs and batch-stage timings for 00:03–00:10 IST, Redis client and Elasticsearch latency, and active deployment image/environment plus rollout/HPA events.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Cloud Monitoring Pub/Sub metrics | Acknowledgements fell 95.6%, ack p50 reached 128.57s, and streaming pulls became suspended. Backlog peaked at 312,941 at 00:24 IST and drained to 284 by 00:35 on December 8. | ✓ |
| Cloud Monitoring active-cluster container metrics | Recorded restart deltas were zero; reporting containers increased from 4 to 20. This counters missing-consumer and restart explanations, but does not identify the acknowledgement bottleneck. | ✓ |
| Local worker source | Awaited Redis and telemetry operations could delay batch completion. Redis failures are caught, and deployed-code parity and runtime dependency latency remain unverified. | ✗ |

### Discrepancies
- Layer 1 and deep-dive Pub/Sub findings reuse Cloud Monitoring evidence; they are not independent confirmations of root cause.
- Redis background saves continued after recovery, weakening background-save activity alone as the causal explanation.
- Zero pods and resource limits from the older cluster do not describe the active deployment.
- Denied log access leaves retries, delivery attempts, processing stages and dependency errors unresolved. False-valued skew and infrastructure flags mean unverified, not ruled out.
- Grafana, active deployment revision, readiness and rollout events were unavailable; no two independent sources establish a specific trigger.

## Deep Dive Findings

{
  "status": "partial",
  "workload": "elastic-indexing-conv-opp-events-sub",
  "worker": "crm-conversations-opportunity-sync-worker",
  "timezone": "Asia/Kolkata",
  "summary": "Saved incident metrics establish active consumers, zero recorded restarts and scaling during the slowdown. Acknowledgement latency and outstanding-message suspension increased together. Redis remains a candidate, not a confirmed cause.",
  "rootCause": {
    "confirmed": false,
    "category": "unresolved_acknowledgement_delay",
    "confidence": "low",
    "redisHypothesis": "Background-save timing correlates with onset, but client latency and batch-stage evidence remain unavailable."
  },
  "findings": [
    {
      "category": "active_cluster_health",
      "evidence": "Saved Cloud Monitoring responses identify gke-workers-usc1-prd. Across 21 observed container series, recorded restart deltas totaled zero during December 7 23:56–December 8 00:40 IST.",
      "resourceUsage": "Maximum observed CPU was 0.331 cores per container; maximum non-evictable memory was 270.3 MiB.",
      "limitation": "These metrics do not establish readiness, active resource limits or absence of pod replacement."
    },
    {
      "category": "scaling_without_immediate_recovery",
      "evidence": "Containers reporting uptime increased from 4 at 00:03 to 20 at 00:10. At 00:24, 20 containers still reported uptime while 98 of 100 streaming pulls were suspended_max_outstanding_messages_exceeded.",
      "interpretation": "Consumers were present and scaled during the incident; adding consumers did not immediately clear the constraint.",
      "limitation": "Metric series counts are not HPA desired-replica counts. HPA events remain unavailable."
    },
    {
      "category": "acknowledgement_delay",
      "evidence": "Saved acknowledgement p50 increased from 1.50 seconds at 00:00 to 6.33 seconds at 00:03 and 128.57 seconds at 00:06. At 00:06 all 20 observed streams were suspended. By 00:35 p50 was 0.95 seconds and all 100 streams were unsuspended.",
      "interpretation": "This supports an acknowledgement-delay bottleneck, but does not identify which processing or acknowledgement stage caused it."
    },
    {
      "category": "additional_awaited_dependency",
      "evidence": "Local processBatch awaits addStatsToMonitoringIndex after processing and before returning success/failed results. That helper awaits ESClient.sendElasticLoggingEvent. Its totalProcessingTimeMs value is calculated before this awaited telemetry operation.",
      "interpretation": "Telemetry latency could delay batch return while remaining absent from the reported processing duration. This is an additional hypothesis, not observed runtime causation.",
      "source": "marketplace-backend HEAD 5c038e5c0e7395b11222bcf019246b16391c286c",
      "limitation": "Deployed image and library implementation remain unverified."
    },
    {
      "category": "redis_counterevidence",
      "evidence": "Local watermark reads catch failures and continue with synchronization; watermark writes catch failures and continue. Prior-pass evidence also showed background-save activity continuing after backlog recovery.",
      "interpretation": "Redis command latency could still block sequential awaits, but Redis errors do not necessarily fail batches, and background-save presence alone does not explain recovery."
    }
  ],
  "evidenceSources": [
    "/private/tmp/conv-opp-{restart,cpu,memory,uptime,ack_p50,open_streaming_pulls}.json",
    "apps/conversations/workers/crm-conversations-opportunity-sync-worker.ts",
    "apps/conversations/workers/conversation-opportunity-sync.ts",
    "apps/elastic-indexing/workers/helpers/utils.ts"
  ],
  "access": {
    "method": "Read-only inspection of saved Cloud Monitoring API responses and local source.",
    "logs": "No ClickStack connector or native browser tool was available. Previously denied Cloud Logging and expired HyperDX paths were not repeated.",
    "parallelExecution": "Required subagent creation failed with a thread-store error.",
    "productionChanges": false
  },
  "remainingGaps": [
    "Worker errors, retries and delivery attempts during 00:03–00:10 IST.",
    "Redis client, Elasticsearch search/bulk and telemetry-publish latency.",
    "Active deployment image/environment, readiness and rollout/HPA events."
  ],
  "logQueriesUsed": [],
  "evidenceLogs": [],
  "logExplorerUrls": [],
  "nextAction": "Retrieve ClickStack logs for the worker during December 8 00:03–00:10 IST and correlate watermark, search/bulk and telemetry delays against the active deployed revision."
}

## Evidence

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.labels.container_name%3D%22crm-conversations-opportunity-sync-worker%22%0Aseverity%3DWARNING%0AjsonPayload.message%3D~%22SLOW_EVENT%7Clock%7Ctimeout%7CDEADLINE_EXCEEDED%7CECONNREFUSED%22;timeRange=2026-12-07T18%3A28%3A00Z%2F2026-12-07T18%3A38%3A00Z?project=highlevel-backend)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 12

**Total worker time**: 923.6s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 37.0s | ✗ grafana: unknown |
| grafana-worker | worker | 68.1s | ✓ |
| kubectl-worker | worker | 182.5s | ✓ |
| log-explorer-worker | worker | 96.0s | ✓ |
| triage | worker | 18.0s | ✓ |
| triage_llm_ranking | decision | 32.3s | ✓ |
| deep_dive_pass_1 | worker | 138.9s | ✓ |
| follow_up_check | decision | 13.5s | ✓ |
| deep_dive_pass_2 | worker | 196.8s | ✓ |
| follow_up_check | decision | 16.1s | ✓ |
| deep_dive_pass_3 | worker | 101.4s | ✓ |
| cross_validation | worker | 23.1s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/II2FEKMSIGYE7|#142411 Pubsub Unacked Messages above 100k >* via CRM-conversations (*<https://grafana.platform.prd.msgsndr.net/alerting/grafana/b63a12ea-5e7b-408b-9ef0-508df18f736d/view?orgId=1|source>*) AlertValues: Doc for this alert: http://platform.docs/alerts/pubsub-unacked-messages/ Hey, looks like the Unacked messages in the below subscription has gone above the configured threshold. :chart_with_upwards_trend: Subscription: elastic-indexing-conv-opp-events-sub Unacked Messages: 277935 GCP Link: https://console.cloud.google.com/cloudpubsub/subscription/detail/elastic-indexing-conv-opp-events-sub?project=highlevel-backend *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/II2FEKMSIGYE7|#142411 Pubsub Unacked Messages above 100k >* via CRM-conversations (*<https://grafana.platform.prd.msgsndr.net/alerting/grafana/b63a12ea-5e7b-408b-9ef0-508df18f736d/view?orgId=1|source>*) AlertValues: Doc for this alert: <http://platform.docs/alerts/pubsub-unacked-messages/> Hey, looks like the Unacked messages in the below subscription has gone above the configured threshold. :chart_with_upwards_trend: Subscription: elastic-indexing-conv-opp-events-sub Unacked Messages: 277935 GCP Link: <https://console.cloud.google.com/cloudpubsub/subscription/detail/elastic-indexing-conv-opp-events-sub?project=highlevel-backend>
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-08T05:44:14.530Z*