# Alert Investigation: Unknown

**Investigation ID**: inv-2026-12-09-8183bf4f
**Workload**: unknown
**Container**: unknown
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-09T07:26:49.175Z
**Status**: delivering

## Root Cause

**Summary**: Root cause remains unconfirmed. Firestore duration elevation coincided with reported conversations API latency, making dependency waits a supported lead. NAT exhaustion, gateway recurrence, Firestore backend failure and SDK faults are not established causes.
**Confidence**: low
**Category**: undetermined

## Triage

**Primary Anomaly**: none
**Details**: Slack reports conversations latency on 9 Dec 04:15–05:00 IST, but metrics and logs were not queried. CPU, memory, traffic and error anomalies remain unverified. Reported backend latency, outbound NAT drops and the earlier gateway issue are distinct leads. Historical Firestore-latency cases are plausible analogues, not confirmed matches; unknown identifiers do not establish a match or false-positive ingestion.
**Anomalous**: Yes
**Deep Dive Direction**: YES — The triage direction remains appropriate: investigate dependency waits across Firestore, email-isv and Contacts API. Current gateway mapping weakens direct prod-nat attribution; root cause remains unconfirmed.

Need request-linked traces with dependency spans and pod/node identities, incident-time routing and per-node NAT drops, plus historical deployment/configuration changes.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Deep-dive Grafana metrics | Firestore GET mean duration rose across two workloads and two clusters, peaking at 04:25 IST and recovering by 04:50 IST. This overlaps reported API latency but does not establish request-level causation. | ✓ |
| Slack context | Reports conversations latency during 04:15–05:00 IST without coincident gateway disconnects. The Firestore failure details come from an automated investigation, not independently retrieved logs. | ✓ |
| Cloud Monitoring NAT metrics | Both previously mapped workload NAT gateways recorded zero resource-exhaustion drops during the incident. Drops on other gateways do not establish impact on these requests. | ✗ |
| Historical Kubernetes metrics | Sampled workload images retained one digest. This weakens an incident-window image-rollout hypothesis but does not exclude earlier defects or configuration changes. | ✗ |

### Discrepancies
- Metrics and Slack corroborate overlapping symptoms, not the complete dependency-wait-to-API-latency causal chain.
- Five-minute Firestore means do not verify the reported 182–203-second RPC failures; request logs and traces were unavailable.
- Zero drops on previously mapped gateways weaken direct NAT attribution, but incident-time routing and downstream dependency egress remain unverified.
- Initial Layer 1 checks were unscoped; their null, false and empty results cannot establish healthy resources or absence of errors.
- Firestore instrumentation confirms dependency use, but proving causation requires slow-request spans; fast Firestore spans on affected requests would contradict that attribution.

## Deep Dive Findings

{
  "status": "partial",
  "summary": "Fresh metrics confirm simultaneous Firestore read-duration increases across both clusters. Their previously mapped NAT gateways recorded zero drops during the incident. Historical pod/node identities and image digests were recovered, but request-linked causation remains unconfirmed.",
  "incident_window_ist": "2026-12-09 04:15–05:00",
  "findings": [
    {
      "finding": "Firestore GET mean duration peaked at 04:25 IST across three workload/cluster combinations.",
      "measurement": "Five-minute rate(latency_sum) / rate(latency_count), sampled every five minutes.",
      "values": [
        {
          "workload": "conversations-send-message-workflows-api",
          "cluster": "servers-usc1-prd-cluster",
          "baseline_0410": 17.91,
          "peak_0425": 527.67
        },
        {
          "workload": "conversations-messages-send-api",
          "cluster": "servers-usc1-prd-cluster",
          "baseline_0410": 17.69,
          "peak_0425": 395.42
        },
        {
          "workload": "conversations-messages-send-api",
          "cluster": "web-users-servers-usc1-prd-cluster",
          "baseline_0410": 21.74,
          "peak_0425": 819.87
        }
      ],
      "units": "Milliseconds according to the locally installed @platform-core/firestore instrumentation; deployed package equivalence was not verified.",
      "recovery": "Means returned to approximately 15–17 by 04:50 IST.",
      "interpretation": "Supports shared dependency degradation, but aggregate means do not independently verify the reported 182–203-second failures or identify their initiating cause."
    },
    {
      "finding": "Fresh Cloud Monitoring queries weaken direct NAT-exhaustion attribution.",
      "window_utc": "2026-12-08T22:45:00Z/2026-12-08T23:30:00Z",
      "out_of_resources_dropped_packets": {
        "servers-usc1-prd-nat": 0,
        "prod-servers-nat": 0,
        "prod-nat": 112733,
        "gke-workers-usc1-prd-nat": 12569
      },
      "limitation": "Gateway-level measurements; prior-pass current subnet mappings were not revalidated. Historical request routing and downstream dependency egress remain unknown."
    },
    {
      "finding": "Historical Kubernetes metrics recovered pod/node identities and deployment image evidence.",
      "window_ist": "2026-12-09 04:00–05:10",
      "details": "451 pod-info series span 114 nodes in servers-usc1-prd-cluster and 38 in web-users-servers-usc1-prd-cluster. Both queried workloads showed one image_spec digest across the sampled window.",
      "image_digest": "sha256:84bd7971923cfaa59a9858a4ab80344fbf5b572caeeffe9db29af04f0dbe659f",
      "limitation": "These are historical inventory identities, not identified slow-request pods. Stable sampled image identity does not exclude configuration changes or an earlier deployment defect."
    }
  ],
  "root_cause": null,
  "confidence": "Low for causal attribution; Firestore duration elevation is directly supported by metrics.",
  "queries_used": {
    "grafana": [
      "sum by(container,cluster,method)(rate(firestore_query_latency_sum{container=~\"conversations-send-message-workflows-api|conversations-messages-send-api\"}[5m])) / sum by(container,cluster,method)(rate(firestore_query_latency_count{container=~\"conversations-send-message-workflows-api|conversations-messages-send-api\"}[5m]))",
      "kube_pod_info{pod=~\"(conversations-send-message-workflows-api|conversations-messages-send-api)-.*\"}",
      "kube_pod_container_info{container=~\"conversations-send-message-workflows-api|conversations-messages-send-api\"}"
    ],
    "cloud_monitoring": {
      "filter": "metric.type=\"router.googleapis.com/nat/dropped_sent_packets_count\"",
      "alignment": "ALIGN_SUM, 300 seconds",
      "pagination": "Complete; no next page."
    }
  },
  "log_queries_used": [],
  "log_explorer_urls": [],
  "sources": [
    "https://grafana.platform.prd.msgsndr.net",
    "https://console.cloud.google.com/monitoring/metrics-explorer?project=highlevel-backend",
    "https://hyperdx.clickhouse.cloud"
  ],
  "limitations": [
    "ClickStack /api/sources failed with connection reset. Automatic approval rejected the read-only escalated retry with 'approval request failed'; no request-log or trace query executed.",
    "Request-linked dependency spans, per-node NAT drops and incident-time routing remain unavailable.",
    "Email-isv, Contacts API and historical configuration changes were not independently verified in this pass.",
    "Parallel-agent launch failed because the executor could not load its thread context."
  ],
  "next_action": "Retrieve production ClickStack traces for slow requests, then join their pod identities to the recovered historical node inventory. Establish dependency destinations and incident-time routing before attributing NAT, Firestore backend, or SDK faults."
}

## Evidence

### Related incidents
- [NAT port exhaustion and worker migration mitigation — 7–9 Dec](https://gohighlevel.slack.com/archives/CMNNHMQUU/p1796675000811349)
- [Internal gateway stable after IDS disabled; overnight backend slowdowns remained — 9 Dec](https://gohighlevel.slack.com/archives/CMNNHMQUU/p1796800041867939)
- [Twilio outbound latency persisted after restart — 9 Dec](https://gohighlevel.slack.com/archives/CMNNHMQUU/p1796800427347509)
- [Workflow-send latency alert and reported Firestore RPC failures — 9 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796770981432409)
- [Conversations API and Twilio token-rotation deployment — 8 Dec](https://gohighlevel.slack.com/archives/C013CG4N7U0/p1796726016952149)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 886.0s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 5.4s | ✓ |
| grafana-worker | worker | 20.6s | ✓ |
| kubectl-worker | worker | 17.9s | ✓ |
| log-explorer-worker | worker | 20.7s | ✓ |
| slack-worker | worker | 63.9s | ✓ |
| triage | worker | 24.2s | ✓ |
| triage_llm_ranking | decision | 43.6s | ✓ |
| deep_dive_pass_1 | worker | 262.7s | ✓ |
| follow_up_check | decision | 18.1s | ✓ |
| deep_dive_pass_2 | worker | 182.4s | ✓ |
| follow_up_check | decision | 17.4s | ✓ |
| deep_dive_pass_3 | worker | 181.6s | ✓ |
| cross_validation | worker | 27.5s | ✓ |

## Alert Context

```
||<@U06TDEJE6KE> for the latency alerts, the gateway was showing latency. There’s a thread in dev that talks about this. <https://gohighlevel.slack.com/archives/CMNNHMQUU/p1796675000811349|https://gohighlevel.slack.com/archives/CMNNHMQUU/p1796675000811349> keep an eye for the latency alerts, the gateway was showing latency. There’s a thread in dev that talks about this. https://gohighlevel.slack.com/archives/CMNNHMQUU/p1796675000811349 keep an eye
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-09T07:44:48.119Z*