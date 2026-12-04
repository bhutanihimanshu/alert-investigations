# Alert Investigation: PubSubUnackedMessages

**Investigation ID**: inv-2026-12-04-1676b8d6
**Workload**: elastic-indexing-conversations-throttled-events-sub
**Container**: elastic-indexing-conversations-throttled-events-sub
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-04T17:26:22.229Z
**Status**: delivering

## Root Cause

**Summary**: Confirmed throughput deficit in a single-replica overflow consumer: backlog grows while acknowledgements continue, and the HPA cannot add replicas. Slower non-ES batch work, including Firestore contact reads, likely worsened throughput. The original ingress trigger and exact slowdown mechanism remain unproven. Evaluate the intentional replica cap against downstream capacity and obtain worker-specific batch/RPC timings before selecting mitigation.
**Confidence**: medium
**Category**: consumer_throughput_deficit

## Triage

**Primary Anomaly**: none
**Details**: Throughput deficit, outside the listed anomaly categories: backlog reached 5.13M, grew approximately 611K/hour, and oldest age reached 15.2 hours. Hourly acknowledgements averaged 36.15/s versus a seven-day median of 76.10/s. One healthy consumer is capped at maxReplicas=1; hourly sent/ack≈1 provides no evidence of sustained retry amplification. Historical candidates inv-2026-08-12-797aee43 and inv-2026-04-23-ffda36cf match the single-replica overflow-lane pattern, but current ingress source and throughput-loss mechanism remain unverified.
**Anomalous**: Yes
**Deep Dive Direction**: YES — triage direction remains correct: ingress exceeds throughput, with slow Firestore contact reads supporting delayed batch acknowledgements as a contributor. Revisions 86 and 87 have identical images and pod specifications; a code regression is not established.

Need Firestore service/client retry and connection metrics, workload-mix changes, deployed-source provenance, and per-batch dependency/acknowledgement-slot timings to explain the slowdown and quantify its throughput impact.

## Cross-Validation

**Confidence**: medium

| Source | Finding | Agrees |
|--------|---------|--------|
| Cloud Monitoring | Backlog exceeded 5.1M and grew approximately 611K/hour; acknowledgements averaged 36.15/s versus a seven-day median of 76.10/s. Hourly sent/ack≈1 argues against sustained retry amplification. | ✓ |
| Kubernetes | One healthy consumer, zero restarts, and HPA maxReplicas=1 independently confirm constrained scaling despite the backlog. Low current resource usage does not establish available processing capacity. | ✓ |
| Application metrics and retained logs | Mean batch duration increased 0.613→1.959s with similar batch sizes and unchanged ES bulk latency. Slow contact reads support Firestore as a contributor, but overlapping read durations cannot quantify lost throughput. | ✓ |
| Firestore service metrics | Database-wide deadline errors increased approximately 9.3×; contact-read latency rose across three indexing consumers. This supports shared read degradation but does not establish worker-specific retries or causation. | ✓ |

### Discrepancies
- The oldest message was already approximately 15.2 hours old; the late-evening slowdown cannot alone explain the backlog's origin.
- Topic-to-subscription mapping remains unverified; publish operations are not confirmed subscription ingress or directly interchangeable with acknowledged messages.
- The Layer 1 log query used the subscription name instead of the worker container. Access failed; empty metrics and false flags do not exclude errors or infrastructure impact.
- Revisions 86 and 87 have identical images and pod specifications, weakening a deployment-regression hypothesis. Exact deployed dependency versions remain unverified.
- Firestore timing supports a contributor, not the complete causal chain. Worker-specific retries, per-batch dependency timings, and ingress-source attribution remain unavailable.

## Deep Dive Findings

{
  "workload": "elastic-indexing-conversations-throttled-events-sub",
  "assessment": "Overflow ingress exceeds consumer throughput. New evidence supports broader Firestore read degradation contributing to slower batches, but client retries and the exact throughput loss attributable to Firestore remain unproven.",
  "confidence": "medium",
  "comparison_windows_ist": {
    "before": "2026-12-04 20:55–21:25",
    "after": "2026-12-04 22:00–23:00"
  },
  "firestore_service_findings": {
    "scope": "highlevel-backend, default database; not specific to this worker or contacts collection",
    "BatchGetDocuments": {
      "deadline_exceeded_mean_per_five_minutes": {
        "before": 557.17,
        "after": 5172.25
      },
      "successful_requests_mean_per_five_minutes": {
        "before": 52134685.83,
        "after": 61056649.75
      },
      "successful_request_latency_seconds": {
        "before": 0.15426,
        "after": 0.23803,
        "method": "Mean of five-minute service-side p99 values; not a whole-window p99."
      },
      "interpretation": "Deadline errors increased approximately 9.3 times while successful request volume increased 17%. This supports service-level read degradation, but does not attribute individual errors to this worker."
    },
    "client_contact_get_mean_latency_ms": {
      "throttled_worker": [67.76, 111.99],
      "main_worker": [84.28, 118.51],
      "dead_letter_worker": [40.19, 57.08],
      "interpretation": "All three indexing consumers experienced increased contact-read latency, weakening a throttled-worker-only explanation."
    },
    "connections": {
      "before": 763914.97,
      "after": 830168.13,
      "limitation": "This metric counts mobile-client and Admin SDK listener connections. It does not measure this worker's gRPC channels or prove connection exhaustion."
    }
  },
  "throughput_impact": {
    "whole_batch_mean_seconds": {
      "before": 0.613,
      "after": 1.959
    },
    "es_bulk_mean_seconds": {
      "before": 0.140,
      "after": 0.135
    },
    "mean_batch_size": {
      "before": 39.60,
      "after": 38.09
    },
    "interpretation": "Batches took approximately 3.2 times longer despite similar sizes and unchanged ES bulk latency. Additional time lies outside the measured ES bulk operation.",
    "retained_slow_reads": {
      "count": 47,
      "total_elapsed_read_seconds": 1522.31,
      "coverage_ist": "22:13:12–22:40:13",
      "limitation": "Reads overlap across concurrent work. Summed durations cannot be converted into blocked batch time or lost acknowledgements."
    },
    "capacity_boundary": "Even restoring the previously measured 89.63 local acknowledgements/s would remain below the prior pass's approximately 190 publish operations/s. Fixing latency alone would not necessarily drain the backlog; these counters are not an exact message-conservation calculation."
  },
  "workload_mix": {
    "es_update_success_per_second": [57.47, 25.92],
    "outdated_messages_per_second": [30.85, 10.62],
    "contact_reads_per_local_ack_approximate": [0.64, 0.69],
    "contact_id_field_create_events_per_second": [6.3208, 0.0005],
    "interpretation": "Processed field-change mix shifted substantially, while contact reads per acknowledgement increased modestly. Field-create events are not equivalent to newly created conversations. No tenant or document-level evidence explains why reads became slower."
  },
  "retry_and_provenance": {
    "client_metrics": "No retry or connection metrics appeared in the worker-scoped metric-name discovery.",
    "local_sdk": "Installed Firestore BatchGetDocuments configuration retries DEADLINE_EXCEEDED, RESOURCE_EXHAUSTED, INTERNAL and UNAVAILABLE. This establishes a possible mechanism, not observed deployed-client retries.",
    "live_image_digest": "sha256:ea461edf2981fd451c9d360e8e317c43763bfdb8d9f290b7d67689482229ffca",
    "deployed_bundle_inspection": "Blocked: Kubernetes denied pods/exec. Exact deployed source and dependency versions remain unverified.",
    "revision_conclusion": "Previous comparison established identical images and pod specifications for revisions 86 and 87; no new evidence establishes a code regression."
  },
  "remaining_gaps": [
    "Worker-specific Firestore RPC attempts, status codes and channel telemetry.",
    "Per-batch identifiers linking contact reads, Redis operations, cleanup and acknowledgements.",
    "Image build provenance or SBOM matching the deployed digest."
  ],
  "log_queries_used": [
    "Parsed retained /private/tmp/throttled-pass2-logs.txt for FIRESTORE_SLOW_QUERY_DETECTED; no new historical log retrieval."
  ],
  "metric_queries_used": [
    "Cloud Monitoring: firestore.googleapis.com/api/request_count with ALIGN_SUM and api/request_latencies with ALIGN_PERCENTILE_99, five-minute intervals; filtered returned series to the default database.",
    "Cloud Monitoring: firestore.googleapis.com/network/active_connections with ALIGN_MEAN.",
    "Grafana VictoriaMetrics: worker-scoped Firestore latency, batch duration, ES duration, processing outcomes and field-change rates."
  ],
  "log_explorer_urls": [],
  "access_limitations": "Production Cloud Logging is decommissioned; no ClickStack connector was available. Subagent launch failed. Independent queries ran concurrently using native gcloud credentials and a validated Grafana browser-cookie session.",
  "execution": "Read-only. No production changes, messages or additional orchestrator investigation."
}

## Evidence

### Dashboards (incident window)
- [Unacked messages — throttled conversations subscription exceeds 5.1 million](https://prod.grafana.leadconnectorhq.com/d/ffex8olsxa9kwc?orgId=1&var-datasource=LI7N5rfVz&var-projectId=highlevel-backend&var-subscriptionId=elastic-indexing-conversations-throttled-events-sub&from=1796403382229&to=1796405382000&viewPanel=1)
- [Acknowledgements — throttled conversations subscription has reduced throughput](https://prod.grafana.leadconnectorhq.com/d/ffex8olsxa9kwc?orgId=1&var-datasource=LI7N5rfVz&var-projectId=highlevel-backend&var-subscriptionId=elastic-indexing-conversations-throttled-events-sub&from=1796403382229&to=1796405382000&viewPanel=3)
- [Nack requests — throttled conversations subscription below baseline median](https://prod.grafana.leadconnectorhq.com/d/ffex8olsxa9kwc?orgId=1&var-datasource=LI7N5rfVz&var-projectId=highlevel-backend&var-subscriptionId=elastic-indexing-conversations-throttled-events-sub&from=1796403382229&to=1796405382000&viewPanel=6)

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.labels.container_name%3D%22elastic-indexing-conversations-throttled-events-sub%22%0Aseverity%3E%3DERROR%0AjsonPayload.message%3D~%22ECONNREFUSED%7CDEADLINE_EXCEEDED%7Ctimeout%7Cerror%22;timeRange=2026-12-04T17%3A21%3A00Z%2F2026-12-04T17%3A31%3A00Z?project=highlevel-backend)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 12

**Total worker time**: 1457.3s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 7.0s | ✓ |
| grafana-worker | worker | 197.1s | ✓ |
| kubectl-worker | worker | 182.6s | ✓ |
| log-explorer-worker | worker | 162.3s | ✓ |
| triage | worker | 17.1s | ✓ |
| triage_llm_ranking | decision | 41.8s | ✓ |
| deep_dive_pass_1 | worker | 334.6s | ✓ |
| follow_up_check | decision | 13.8s | ✓ |
| deep_dive_pass_2 | worker | 246.7s | ✓ |
| follow_up_check | decision | 13.1s | ✓ |
| deep_dive_pass_3 | worker | 216.3s | ✓ |
| cross_validation | worker | 25.0s | ✓ |

## Alert Context

```
||*<https://prod.grafana.leadconnectorhq.com/a/grafana-oncall-app/alert-groups/I9GYJHVVMZILH|#141780 Pubsub Unacked Messages above 5million>* via CRM-conversations (*<https://prod.grafana.leadconnectorhq.com/alerting/grafana/e86b2cb5-9fa9-4384-b29b-2eaf16b57717/view?orgId=1|source>*) AlertValues: Doc for this alert: <http://platform.docs/alerts/pubsub-unacked-messages/> Hey, looks like the Unacked messages in the below subscription has gone above the configured threshold. :chart_with_upwards_trend: Subscription: elastic-indexing-conversations-throttled-events-sub Unacked Messages: 5094615 GCP Link: <https://console.cloud.google.com/cloudpubsub/subscription/detail/elastic-indexing-conversations-throttled-events-sub?project=highlevel-backend> *<https://prod.grafana.leadconnectorhq.com/a/grafana-oncall-app/alert-groups/I9GYJHVVMZILH|#141780 Pubsub Unacked Messages above 5million>* via CRM-conversations (*<https://prod.grafana.leadconnectorhq.com/alerting/grafana/e86b2cb5-9fa9-4384-b29b-2eaf16b57717/view?orgId=1|source>*) AlertValues: Doc for this alert: <http://platform.docs/alerts/pubsub-unacked-messages/> Hey, looks like the Unacked messages in the below subscription has gone above the configured threshold. :chart_with_upwards_trend: Subscription: elastic-indexing-conversations-throttled-events-sub Unacked Messages: 5094615 GCP Link: <https://console.cloud.google.com/cloudpubsub/subscription/detail/elastic-indexing-conversations-throttled-events-sub?project=highlevel-backend>
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-04T17:47:18.346Z*