# Alert Investigation: PubSubUnackedMessages

**Investigation ID**: inv-2026-12-09-527f6d85
**Workload**: crm-conversations-sla-reporting-events-sub
**Container**: crm-conversations-sla-reporting-events-sub
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-09T15:54:26.867Z
**Status**: delivering

## Root Cause

**Summary**: The backlog alert is validated. A brief publishing increase coincided with reduced acknowledgement throughput, followed by continued accumulation during active processing. Why throughput declined remains unresolved; ClickHouse saturation is not established.
**Confidence**: low
**Category**: undetermined

## Triage

**Primary Anomaly**: none
**Details**: Confirmed backlog growth during active processing: 40,209→60,096 messages from 20:55–21:26 IST on December 9; the reported 56,705 matches subscription metrics at 21:22 IST and exceeds the 50,000 threshold. Acknowledgements remained 3,988–4,793/min. Queue accumulation is anomalous, but no CPU, memory, traffic or error spike is established. Pod health and logs are unavailable.
**Anomalous**: Yes
**Deep Dive Direction**: YES — the triage direction remains correct: investigate consumer blocking and shared dependency latency. ClickHouse saturation is unproven; event mix and batch occupancy remain alternatives.

Need production insert/async-flush latency versus baseline around 20:04 IST, worker retry logs, batch sizes/durations, event mix, and verified deployed source/library versions plus runtime flow-control and acknowledgement settings.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Cloud Monitoring subscription metrics | Confirmed 56,705 undelivered messages at 21:22 IST, exceeding 50,000. Backlog continued growing despite active acknowledgements. | ✓ |
| Cloud Monitoring onset analysis | Publishing rose 41.2% briefly while acknowledgement throughput fell 33.5%. This supports accumulation from insufficient processing throughput, but is the same underlying source as the subscription findings. | ✓ |
| Local source inspection | Insert timeouts and retries could block processing, but deployed versions and actual production latency are unverified. This does not independently confirm the cause. | ✗ |
| Production logs and Kubernetes | Access failures prevented verification of retries, dependency latency, pod health and deployment changes. | ✗ |

### Discrepancies
- No root-cause hypothesis has support from two independent sources.
- Triage labels the primary anomaly as none, although backlog growth and reduced acknowledgement throughput are established.
- Declared base-worker version 2.29.0 differs from locally installed 2.28.1; deployed behavior is unknown.
- Missing expiry metrics and unavailable logs do not establish zero expirations, healthy consumers or absence of retries.
- Falsification remains incomplete: normal production insert latency would weaken the ClickHouse-blocking hypothesis; reduced pod capacity or changed event mix could explain the throughput drop.
- The legacy Log Explorer URL is unverified and cannot serve as evidence.

## Deep Dive Findings

{
  "status": "partial",
  "workload": "crm-conversations-sla-reporting-events-sub",
  "summary": "A brief publishing increase coincided with a 33.5% acknowledgement-throughput drop. Publishing subsequently approached baseline while processing remained lower, sustaining backlog growth. ClickHouse saturation remains unproven.",
  "rootCause": {
    "confirmed": false,
    "confidence": "low",
    "hypotheses": [
      "Consumer blocking on inserts, async flush or application retries.",
      "Changed event mix or batch occupancy increasing processing time.",
      "Reduced consumer capacity; pod health remains unavailable."
    ]
  },
  "verifiedMetrics": {
    "date": "2026-12-09",
    "timezone": "Asia/Kolkata",
    "accessPath": "Existing gcloud authentication to Cloud Monitoring REST",
    "publishing": {
      "baselineMessagesPerMinute": 4887.25,
      "baselineWindow": "19:55–20:03",
      "burstMessages": 6901,
      "burstWindow": "20:03–20:04",
      "increasePercent": 41.2,
      "laterObservedMeanMessagesPerMinute": 4982.3,
      "limitation": "Topic query returned 17 of 20 expected minute samples; later mean includes observed samples only."
    },
    "acknowledgements": {
      "baselineMessagesPerMinute": 4929.5,
      "baselineWindow": "19:50–20:03",
      "onsetMessagesPerMinute": 3277.5,
      "onsetWindow": "20:04–20:08",
      "decreasePercent": 33.5,
      "subsequentApproximateMessagesPerMinute": 4400
    },
    "backlog": [
      {"time": "20:04", "messages": 589},
      {"time": "20:05", "messages": 2731},
      {"time": "20:30", "messages": 21686},
      {"time": "21:36", "messages": 66125}
    ],
    "latestOldestUnackedAgeSeconds": 3171,
    "retryEvidence": "nack_requests is a GAUGE, not a per-minute rate; samples showed no onset jump. Dead-letter messages occurred before and after onset. Expired-ack-deadline metrics returned no series, which does not prove zero expirations."
  },
  "newSourceFindings": [
    {
      "finding": "package.json and yarn.lock specify base-worker 2.29.0, but installed node_modules contains 2.28.1.",
      "implication": "Previous installed-library findings cannot establish deployed batch concurrency, timers or acknowledgement behavior.",
      "sources": ["package.json:107", "yarn.lock:3852", "node_modules/@platform-core/base-worker/package.json"]
    },
    {
      "finding": "Insert retry messages are logged at INFO; missing-field batch failures can be WARNING.",
      "implication": "An ERROR-only query would miss successful application retries and some message failures.",
      "sources": [
        "apps/conversations/src/sla-reporting/sla-reporting.clickhouse.ts:350",
        "apps/conversations/workers/crm-conversations-sla-reporting-worker.ts:478"
      ]
    },
    {
      "finding": "The 1.5-second retry comment describes backoff only. Each insert attempt has a configured 30-second timeout, with up to three attempts.",
      "implication": "Timeout-driven processing could approach 91.5 seconds plus overhead; this is a source-derived possibility, not observed production latency."
    }
  ],
  "logQueries": [
    {
      "purpose": "Onset severity histogram",
      "sql": "SELECT toStartOfMinute(timestamp) AS minute, log_level, count() AS n FROM prod_logs.fluentLogsAllClusters WHERE timestamp >= '2026-12-09 14:29:00' AND timestamp < '2026-12-09 14:39:00' AND deployment_name IN ('crm-conversations-sla-reporting','crm-conversations-sla-reporting-worker') GROUP BY minute, log_level ORDER BY minute, log_level",
      "status": "failed",
      "error": "Grafana CLI login refresh failed with ECONNRESET. Automatic approval review rejected the read-only retry outside the sandbox with 'approval request failed'."
    }
  ],
  "remainingEvidence": [
    "Actual SLA ClickHouse insert and async-flush latency versus baseline.",
    "Worker retry logs, event mix and batch-size/duration distributions.",
    "Pod health, deployed image/library version and rendered runtime settings."
  ],
  "limitations": [
    "Kubernetes API connections reset and timed out; pod health and deployment changes remain unverified.",
    "No production logs were retrieved; errors, retries and identity skew cannot be excluded.",
    "Local source findings are not verified production behavior."
  ],
  "evidenceLogs": [],
  "logExplorerUrls": [],
  "changesMade": []
}

## Evidence

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.labels.container_name%3D%22crm-conversations-sla-reporting%22%0Aseverity%3E%3DERROR%0AjsonPayload.message%3D~%22SLA%20Reporting%7CECONNREFUSED%7CDEADLINE_EXCEEDED%7Ctimeout%22;timeRange=2026-12-09T15%3A24%3A00Z%2F2026-12-09T16%3A00%3A00Z?project=highlevel-backend)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 12

**Total worker time**: 975.5s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 9.4s | ✗ grafana: unknown |
| grafana-worker | worker | 39.3s | ✓ |
| kubectl-worker | worker | 102.0s | ✓ |
| log-explorer-worker | worker | 154.6s | ✓ |
| triage | worker | 20.2s | ✓ |
| triage_llm_ranking | decision | 42.1s | ✓ |
| deep_dive_pass_1 | worker | 266.9s | ✓ |
| follow_up_check | decision | 13.4s | ✓ |
| deep_dive_pass_2 | worker | 107.2s | ✓ |
| follow_up_check | decision | 14.7s | ✓ |
| deep_dive_pass_3 | worker | 178.3s | ✓ |
| cross_validation | worker | 27.5s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IFA5WSKHJ9UFF|#142762 Pubsub Unacked Messages above 50k >* via CRM-conversations (*<https://grafana.platform.prd.msgsndr.net/alerting/grafana/a6cdb79b-c9b7-4122-8f0e-09c7e58ebcd1/view?orgId=1|source>*) AlertValues: Doc for this alert: http://platform.docs/alerts/pubsub-unacked-messages/ Hey, looks like the Unacked messages in the below subscription has gone above the configured threshold. :chart_with_upwards_trend: Subscription: crm-conversations-sla-reporting-events-sub Unacked Messages: 56705 GCP Link: https://console.cloud.google.com/cloudpubsub/subscription/detail/crm-conversations-sla-reporting-events-sub?project=highlevel-backend *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IFA5WSKHJ9UFF|#142762 Pubsub Unacked Messages above 50k >* via CRM-conversations (*<https://grafana.platform.prd.msgsndr.net/alerting/grafana/a6cdb79b-c9b7-4122-8f0e-09c7e58ebcd1/view?orgId=1|source>*) AlertValues: Doc for this alert: <http://platform.docs/alerts/pubsub-unacked-messages/> Hey, looks like the Unacked messages in the below subscription has gone above the configured threshold. :chart_with_upwards_trend: Subscription: crm-conversations-sla-reporting-events-sub Unacked Messages: 56705 GCP Link: <https://console.cloud.google.com/cloudpubsub/subscription/detail/crm-conversations-sla-reporting-events-sub?project=highlevel-backend>
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-09T16:09:43.289Z*