# Alert Investigation: PubSubUnackedMessages

**Investigation ID**: inv-2026-12-18-2b9af347
**Workload**: crm-conversations-attachments-metadata-events-sub
**Container**: crm-conversations-attachments-metadata-events-sub
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-18T14:22:32.044Z
**Status**: delivering

## Root Cause

**Summary**: A real, recovered backlog coincided with invalid attachment markers triggering unsupported-scheme HEAD retries while autoscaling reached 10 replicas. Metrics and traces support retry overhead as a plausible contributor, but do not establish the full causal chain or quantify publisher versus consumer effects. Continued acknowledgements and zero sampled restarts argue against a complete consumer outage. Validate the worker mapping, ingress timeline and retry durations before attributing the incident conclusively.
**Confidence**: medium
**Category**: unconfirmed_throughput_imbalance_with_attachment_retry_overhead

## Triage

**Primary Anomaly**: none
**Details**: Confirmed transient backlog, but none of the listed causal anomaly types is established. Sources report peaks of 224,335–241,822 messages and recovery to 118–153; their timestamps disagree. Acknowledgements continued during recovery. Missing incident-time pod health and log coverage prevent ruling out consumer degradation or retries; absent nack samples do not mean zero nacks.
**Anomalous**: Yes
**Deep Dive Direction**: YES — The triage direction remains broadly correct, but processing slowdown is now confirmed: unsupported-scheme HTTP HEAD retries added approximately 3 seconds per affected message alongside the publisher burst.

More data is needed to quantify each factor’s contribution and explain scaling: deployed HPA configuration and incident-time metrics, malformed attachment values and publisher identities, and nack/expired-deadline counts.

## Cross-Validation

**Confidence**: medium

| Source | Finding | Agrees |
|--------|---------|--------|
| PubSub metrics | Confirm a transient backlog above 224,000 messages followed by recovery to 118–153. Acknowledgements continued; metrics alone do not distinguish increased ingress from reduced processing throughput. | ✓ |
| ClickHouse traces | Recorded 4,922 unsupported-protocol HEAD failures across 1,654 parent spans at 19:40–19:45 IST, all targeting #from markers. This supports unnecessary retry work during backlog growth, but not its total contribution. | ✓ |
| Incident-time Kubernetes metrics | HPA scaled from 2 to its 10-replica ceiling by 19:44 IST. Sampled restart increases were zero, arguing against a crash loop; aggregate CPU and memory cannot exclude individual-pod pressure. | ✓ |
| Initial application-log and kubectl checks | Inconclusive: logs targeted a different deployment identity, and Kubernetes API access failed. These checks neither corroborate nor disprove the proposed cause. | ✗ |

### Discrepancies
- Backlog peaks disagree: 224,335 at 19:48 versus 241,822 at 19:44 IST; recovery timestamps also differ.
- Publisher burst is asserted but no topic-ingress measurements are supplied to independently establish it.
- Approximately 3 seconds of retry delay per affected message is reported, but supporting timing evidence is absent from the supplied findings.
- Missing nack, expiry and dead-letter samples do not establish zero retries. HTTP attempts are not PubSub redeliveries or unique message counts.
- Worker-to-subscription mapping remains inconsistent across sources; no deployment-change history or verified application-log URL is supplied.

## Deep Dive Findings

{
  "status": "recovered_per_prior_pass",
  "rootCause": {
    "category": "publisher_burst_with_application_retry_delay",
    "confidence": "medium",
    "summary": "Unsupported-scheme HEAD retries added approximately 3 seconds to affected processing. New evidence identifies the invalid inputs as #from%23: markers and confirms backlog-based autoscaling reached its 10-replica ceiling.",
    "limitation": "The relative contributions of publisher volume and retry delay remain unquantified."
  },
  "newFindings": {
    "malformedInputs": {
      "windowIST": "2026-12-18 19:40–19:45",
      "unsupportedSchemeAttempts": 4922,
      "distinctParentSpanIds": 1654,
      "attemptsWithFromMarkerPrefix": 4922,
      "redactedExample": "#from%23:+[phone-number]",
      "interpretation": "All sampled unsupported-scheme failures targeted fragment-like markers rather than HTTP URLs. Counts represent sampled HTTP attempts and parent spans, not population message counts or PubSub redeliveries.",
      "publisherIdentity": "Unresolved; searches for these marker literals in both conversations source trees returned no matches."
    },
    "deployedScaling": {
      "source": "Incident-time kube-state-metrics through Grafana",
      "cluster": "gke-workers-usc1-prd",
      "hpa": "conversations-attachments-metadata-go-worker-hpa",
      "minReplicas": 2,
      "maxReplicas": 10,
      "targets": {
        "cpuUtilizationPercent": 70,
        "memoryUtilizationPercent": 70,
        "undeliveredMessagesAverage": 1500
      },
      "timelineIST": [
        {"time": "19:40", "current": 2, "desired": 2},
        {"time": "19:42", "current": 4, "desired": 8},
        {"time": "19:44", "current": 10, "desired": 10},
        {"time": "19:56", "current": 10, "desired": 10},
        {"time": "19:58", "current": 2, "desired": 2}
      ],
      "interpretation": "The deployed HPA includes a backlog target missing from the prior configuration summary. Scaling is consistent with backlog-driven demand; the exact controller decision was not retrieved."
    },
    "podHealth": {
      "windowIST": "2026-12-18 19:30–20:00",
      "samplingSeconds": 120,
      "restartIncrease": "Zero at every sampled five-minute interval.",
      "aggregateCpuPeakCores": 1.355,
      "aggregateWorkingSetPeakBytes": 717619200,
      "interpretation": "Observed metrics argue against a crash loop. Aggregate resource values do not establish individual-pod saturation or its absence."
    },
    "pubsubRetries": {
      "nacks": null,
      "expiredAckDeadlines": null,
      "result": "Incident-window exported metric query returned no series. Zero retries cannot be concluded."
    }
  },
  "logQueriesUsed": [
    "SELECT SpanAttributes FROM prod_logs.otel_traces WHERE Timestamp >= '2026-12-18 14:10:00' AND Timestamp < '2026-12-18 14:11:00' AND ServiceName='conversations-attachments-metadata-go-worker' AND SpanName='HTTP HEAD' AND StatusCode='Error' LIMIT 3",
    "SELECT count() attempts,uniqExact(ParentSpanId) parents,countIf(startsWith(SpanAttributes['url.full'],'#from')) fromMarkers FROM prod_logs.otel_traces WHERE Timestamp >= '2026-12-18 14:10:00' AND Timestamp < '2026-12-18 14:15:00' AND ServiceName='conversations-attachments-metadata-go-worker' AND SpanName='HTTP HEAD' AND StatusMessage LIKE '%unsupported protocol%'"
  ],
  "evidenceLogs": [],
  "logExplorerUrls": [],
  "dashboardUrl": "https://grafana.platform.prd.msgsndr.net/d/ffex8olsxa9kwc?var-subscriptionId=crm-conversations-attachments-metadata-events-sub&from=1797602400000&to=1797604200000",
  "limitations": [
    "Prior backlog peak timestamps remain unreconciled.",
    "Publisher identity, complete message population and nack/deadline counts remain unavailable.",
    "No verified application-log URL; evidence came from ClickHouse traces and VictoriaMetrics using the existing authenticated Grafana script.",
    "Required subagent launch failed with a thread-store error; pod metric checks ran concurrently through shell calls."
  ],
  "recommendedNextStep": "Reject non-HTTP(S) attachment values before HEAD retries, and trace the #from%23: marker producer. Do not increase scaling limits solely on this evidence.",
  "changesMade": false
}

## Evidence

### Dashboards (incident window)
- [Unacked messages — attachments metadata subscription: peak and recovery](https://grafana.platform.prd.msgsndr.net/d/ffex8olsxa9kwc?orgId=1&var-datasource=LI7N5rfVz&var-projectId=highlevel-backend&var-subscriptionId=crm-conversations-attachments-metadata-events-sub&from=1797602400000&to=1797604200000&viewPanel=1)
- [Acknowledgements — attachments metadata subscription: elevated drain throughput](https://grafana.platform.prd.msgsndr.net/d/ffex8olsxa9kwc?orgId=1&var-datasource=LI7N5rfVz&var-projectId=highlevel-backend&var-subscriptionId=crm-conversations-attachments-metadata-events-sub&from=1797602400000&to=1797604200000&viewPanel=3)
- [Grafana dashboard](https://grafana.platform.prd.msgsndr.net/d/ffex8olsxa9kwc?var-subscriptionId=crm-conversations-attachments-metadata-events-sub&from=1797602400000&to=1797604200000)

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.type%3D%22k8s_container%22%0Aresource.labels.container_name%3D%22crm-conversations-attachments-metadata%22%0Aseverity%3E%3DERROR%0AjsonPayload.message%3D~%22Error%20processing%20attachments%20metadata%22;timeRange=2026-12-18T14%3A09%3A00Z%2F2026-12-18T14%3A20%3A00Z?project=highlevel-backend)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 12

**Total worker time**: 658.7s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 3.1s | ✓ |
| grafana-worker | worker | 83.8s | ✓ |
| kubectl-worker | worker | 67.6s | ✓ |
| log-explorer-worker | worker | 89.4s | ✓ |
| triage | worker | 14.7s | ✓ |
| triage_llm_ranking | decision | 34.5s | ✓ |
| deep_dive_pass_1 | worker | 97.9s | ✓ |
| follow_up_check | decision | 11.1s | ✓ |
| deep_dive_pass_2 | worker | 130.0s | ✓ |
| follow_up_check | decision | 11.0s | ✓ |
| deep_dive_pass_3 | worker | 93.2s | ✓ |
| cross_validation | worker | 22.3s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IEJRHXQJK7L1V|#143909 Pubsub Unacked Messages above 10k >* via CRM-conversations (*<https://grafana.platform.prd.msgsndr.net/alerting/grafana/a869c751-a88d-4f06-b984-c4413e22edc3/view?orgId=1|source>*) AlertValues: Doc for this alert: <http://platform.docs/alerts/pubsub-unacked-messages/> Hey, looks like the Unacked messages in the below subscription has gone above the configured threshold. :chart_with_upwards_trend: Subscription: crm-conversations-attachments-metadata-events-sub Unacked Messages: 28379 GCP Link: <https://console.cloud.google.com/cloudpubsub/subscription/detail/crm-conversations-attachments-metadata-events-sub?project=highlevel-backend> *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IEJRHXQJK7L1V|#143909 Pubsub Unacked Messages above 10k >* via CRM-conversations (*<https://grafana.platform.prd.msgsndr.net/alerting/grafana/a869c751-a88d-4f06-b984-c4413e22edc3/view?orgId=1|source>*) AlertValues: Doc for this alert: <http://platform.docs/alerts/pubsub-unacked-messages/> Hey, looks like the Unacked messages in the below subscription has gone above the configured threshold. :chart_with_upwards_trend: Subscription: crm-conversations-attachments-metadata-events-sub Unacked Messages: 28379 GCP Link: <https://console.cloud.google.com/cloudpubsub/subscription/detail/crm-conversations-attachments-metadata-events-sub?project=highlevel-backend>
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-18T14:35:33.439Z*