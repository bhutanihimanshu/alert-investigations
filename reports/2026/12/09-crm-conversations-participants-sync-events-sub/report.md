# Alert Investigation: PubSubOldestUnackedAge

**Investigation ID**: inv-2026-12-09-b064c58f
**Workload**: crm-conversations-participants-sync-events-sub
**Container**: crm-conversations-participants-sync-events-sub
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-09T07:57:08.389Z
**Status**: delivering

## Root Cause

**Summary**: Probable missing-before handling defect: CONTACT creation payloads lacking data.before repeatedly trigger firstName TypeErrors for two contacts, consistent with the small ageing message tail. Continued acknowledgements, low backlog and zero restarts argue against broad capacity loss or consumer crashes. Validate the existing fix against the deployed revision and these payloads; confirm acknowledgement or dead-letter disposition before declaring recovery.
**Confidence**: medium
**Category**: probable_missing_before_snapshot_retry_loop

## Triage

**Primary Anomaly**: none
**Details**: Confirmed oldest-unacked-age breach: age rose approximately 60 seconds/minute to 2492 seconds against an 1800-second threshold. Backlog remained small, acknowledgements continued, sent/ack ratio was 1.0003, and metrics showed zero restarts or expired ack deadlines. This suggests a persistently unacknowledged message tail, outside the listed anomaly categories. Error contents and redelivery identities are unavailable; a poison-message cause is not proven.
**Anomalous**: Yes
**Deep Dive Direction**: YES — the triage direction remains correct, but root cause is unresolved. Need authenticated ClickStack logs from 12:45–13:35 IST showing repeated message/contact IDs, delivery attempts, exceptions and SLOW_EVENT durations, plus the deployed image revision; correlate these to distinguish retries from held-message stalls and verify eventual acknowledgement or dead-letter forwarding.

## Cross-Validation

**Confidence**: medium

| Source | Finding | Agrees |
|--------|---------|--------|
| Cloud Monitoring and Grafana metrics | Age rose to 2912 seconds while backlog stayed small and acknowledgements continued. Sent/ack ratio was 1.0003, with zero observed restarts or expired deadlines. This supports a persistent message tail rather than fleet-wide processing failure. | ✓ |
| ClickHouse worker logs | Two contact identities each appeared in 18 failed payloads lacking data.before, alongside firstName TypeErrors. Repeated failures across pods span the age ramp; no SLOW_EVENT records were found. This supports repeated processing failures rather than continuously held handlers. | ✓ |
| Kubernetes API | Unavailable; cannot independently confirm deployment timing, resource limits or pod events. | ✗ |

### Discrepancies
- Deep-dive high confidence overstates message-level causality: Pub/Sub message IDs and deliveryAttempt progression were unavailable, so repeated publication cannot be conclusively distinguished from redelivery.
- The supplied findings assert success=false on exceptions but do not independently verify that handler path against the deployed image's source revision.
- Pod counts differ across sources and sampling windows; zero observed restarts is consistent.
- Initial log-access failures were superseded by successful queries against fluentLogsNewWorkersCluster. Empty earlier results do not establish absence of errors.
- Recovery was not observed through 13:39 IST. Missing dead-letter metric series does not prove zero forwarding.

## Deep Dive Findings

{
  "workload": "crm-conversations-participants-sync-events-sub",
  "status": "root_cause_identified_incident_ongoing",
  "confidence": "high",
  "rootCause": "CONTACT creation events without a before snapshot repeatedly fail with TypeError: Cannot read properties of undefined (reading 'firstName'). The worker returns success=false on this exception, producing a small persistent retry tail while other messages continue processing.",
  "findings": {
    "affectedContacts": [
      "MTM9lJT5ipRNlwTZOvez",
      "zlODXQvX0t1u8ZE68I9n"
    ],
    "payloadEvidence": "Both identities appeared in 18 failed-event payloads each during 12:45–13:35 IST. All 36 payloads lacked data.before.",
    "source": "SDET_PLATFORM; Automation_Tests_CORE_CRM_CONVERSATIONS_SMOKE_JENKINS_CRM_CONVERSATIONS-SMOKE-TEST",
    "locationId": "VxhTcqXItVFKPBjxVvur",
    "runtimeStack": "ConversationsParticipantsSyncWorker.processMessage at /app/dist/apps/conversations/crm-conversations-participants-sync-worker.js:118:40",
    "alternativeHypothesisChecks": "No SLOW_EVENT records in the requested window. One unrelated Redis-lock failure does not explain the repeated firstName exceptions. Repeated identical contact payloads across pods support retries rather than a continuously held handler.",
    "deliveryAttempts": "No deliveryAttempt field appeared in the window; numeric attempt progression and Pub/Sub message IDs remain unavailable.",
    "latestAge": {
      "timeIst": "2026-12-09T13:38:00+05:30",
      "seconds": 2912,
      "resetObserved": false
    },
    "completion": "Both contacts failed again after 13:38 IST. No successful processing entry appeared for either contact in the checked 13:20–13:39 IST window. Dead-letter metric returned no series; forwarding is not established."
  },
  "deployment": {
    "verifiedAtIst": "2026-12-09T13:30:00+05:30",
    "source": "Grafana kube_pod_container_info",
    "cluster": "gke-workers-usc1-prd",
    "pods": 5,
    "replicaSetHash": "84c7575dcb",
    "imageSpec": "gcr.io/highlevel-backend/marketplace-crm-conversations-participants-sync-worker@sha256:006ad094f5b5254e1bc9731ec9fc0a400bf2fdc00daa97f08dec7f54be1976fa",
    "limitation": "Image digest verified; corresponding Git commit and rollout time not established."
  },
  "evidenceLogs": [
    {
      "timeIst": "2026-12-09T12:48:30.196+05:30",
      "contactId": "MTM9lJT5ipRNlwTZOvez",
      "finding": "Participant-sync failure paired with firstName TypeError; adjacent payload lacks before."
    },
    {
      "timeIst": "2026-12-09T12:48:44.760+05:30",
      "contactId": "MTM9lJT5ipRNlwTZOvez",
      "finding": "Same failure and payload on another pod, 14.564 seconds later."
    },
    {
      "timeIst": "2026-12-09T13:29:01.561+05:30",
      "contactId": "MTM9lJT5ipRNlwTZOvez",
      "finding": "Same contact still failing approximately 40 minutes later."
    },
    {
      "timeIst": "2026-12-09T13:29:37.657+05:30",
      "contactId": "zlODXQvX0t1u8ZE68I9n",
      "finding": "Second contact still failing with the same firstName exception."
    }
  ],
  "access": {
    "method": "Existing Grafana browser session through fetch-from-grafana.ts clickhouse; local gcloud credentials for Monitoring.",
    "importantCorrection": "prod_logs.fluentLogsAllClusters excludes fluentLogsNewWorkersCluster. Querying the latter retrieved the target worker logs; initial empty results were a table-coverage issue."
  },
  "logQueriesUsed": [
    "SELECT toStartOfMinute(timestamp) t, log_level, count() n FROM prod_logs.fluentLogsNewWorkersCluster WHERE timestamp >= '2026-12-09 07:15:00' AND timestamp < '2026-12-09 08:05:00' AND deployment_name='crm-conversations-participants-sync-worker' GROUP BY t,log_level ORDER BY t",
    "SELECT log,count() n,min(timestamp) first,max(timestamp) last FROM prod_logs.fluentLogsNewWorkersCluster WHERE timestamp >= '2026-12-09 07:15:00' AND timestamp < '2026-12-09 08:05:00' AND deployment_name='crm-conversations-participants-sync-worker' AND (log_level='error' OR log LIKE '%SLOW_EVENT%') GROUP BY log ORDER BY n DESC LIMIT 20",
    "SELECT JSONExtractString(log,'key') id,JSONHas(log,'data','before') has_before,count() n FROM prod_logs.fluentLogsNewWorkersCluster WHERE timestamp >= '2026-12-09 07:15:00' AND timestamp < '2026-12-09 08:05:00' AND deployment_name='crm-conversations-participants-sync-worker' AND JSONExtractString(log,'key') IN ('MTM9lJT5ipRNlwTZOvez','zlODXQvX0t1u8ZE68I9n') GROUP BY id,has_before",
    "SELECT countIf(position(raw_log,'deliveryAttempt')>0) attempt_logs,countIf(position(raw_log,'SLOW_EVENT')>0) slow_logs FROM prod_logs.fluentLogsNewWorkersCluster WHERE timestamp >= '2026-12-09 07:15:00' AND timestamp < '2026-12-09 08:05:00' AND deployment_name='crm-conversations-participants-sync-worker'"
  ],
  "logExplorerUrls": [
    {
      "url": "https://grafana.platform.prd.msgsndr.net/explore?orgId=1",
      "datasourceUid": "afure1n2cc3cwd",
      "instructions": "Run the supplied SQL against ClickHouse Prod Logs.",
      "note": "Queries verified through the API; browser view not verified. GCP Log Explorer is no longer the production log source."
    }
  ],
  "recommendedAction": "Validate the existing missing-before fix against these CONTACT creation payloads, including retry behavior. Continue monitoring for age reset and establish acknowledgement or dead-letter disposition before declaring recovery.",
  "changesMade": false
}

## Evidence

### Dashboards (incident window)
- [Oldest age — participants-sync subscription: sustained rise to 41.5 minutes](https://grafana.platform.prd.msgsndr.net/d/ffex8olsxa9kwc?orgId=1&var-datasource=LI7N5rfVz&var-projectId=highlevel-backend&var-subscriptionId=crm-conversations-participants-sync-events-sub&from=1796799600000&to=1796803336448&viewPanel=10)
- [Backlog — participants-sync subscription: only 74 messages outstanding](https://grafana.platform.prd.msgsndr.net/d/ffex8olsxa9kwc?orgId=1&var-datasource=LI7N5rfVz&var-projectId=highlevel-backend&var-subscriptionId=crm-conversations-participants-sync-events-sub&from=1796799600000&to=1796803336448&viewPanel=1)
- [Acknowledgements — participants-sync subscription: processing continues](https://grafana.platform.prd.msgsndr.net/d/ffex8olsxa9kwc?orgId=1&var-datasource=LI7N5rfVz&var-projectId=highlevel-backend&var-subscriptionId=crm-conversations-participants-sync-events-sub&from=1796799600000&to=1796803336448&viewPanel=3)
- [Nack requests — participants-sync subscription: low-volume retries](https://grafana.platform.prd.msgsndr.net/d/ffex8olsxa9kwc?orgId=1&var-datasource=LI7N5rfVz&var-projectId=highlevel-backend&var-subscriptionId=crm-conversations-participants-sync-events-sub&from=1796799600000&to=1796803336448&viewPanel=6)

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.type%3D%22k8s_container%22%0Aresource.labels.container_name%3D~%22crm-conversations-participants-sync.%2A%22%0Aseverity%3E%3DERROR%0AjsonPayload.message%3D~%22Error%7Cerror%7CFailed%7Cfailed%22;timeRange=2026-12-09T07%3A15%3A00Z%2F2026-12-09T07%3A26%3A00Z?project=highlevel-backend)

## Investigation Timeline

**Deep dive passes**: 2
**Worker calls**: 11

**Total worker time**: 843.6s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 3.3s | ✓ |
| grafana-worker | worker | 149.6s | ✓ |
| kubectl-worker | worker | 88.1s | ✓ |
| log-explorer-worker | worker | 142.6s | ✓ |
| triage | worker | 25.1s | ✓ |
| triage_llm_ranking | decision | 33.2s | ✓ |
| deep_dive_pass_1 | worker | 127.4s | ✓ |
| follow_up_check | decision | 13.0s | ✓ |
| deep_dive_pass_2 | worker | 218.7s | ✓ |
| follow_up_check | decision | 16.4s | ✓ |
| cross_validation | worker | 26.1s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IB3L2Q5I4A7RR|#142723 Pubsub Oldest Unacked Messages age above 30mins>* via CRM-conversations (*<https://grafana.platform.prd.msgsndr.net/alerting/grafana/demqv0uteacjkf/view?orgId=1|source>*) AlertValues: Doc for this alert: http://platform.docs/alerts/pubsub-unacked-age/ Hey, looks like the age of the Oldest Unacked message in the below subscription has gone above the configured threshold. :chart_with_upwards_trend: Subscription: crm-conversations-participants-sync-events-sub Age of the Oldest Unacked Messages(seconds): 2131 GCP Link: https://console.cloud.google.com/cloudpubsub/subscription/detail/crm-conversations-participants-sync-events-sub?project=highlevel-backend *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IB3L2Q5I4A7RR|#142723 Pubsub Oldest Unacked Messages age above 30mins>* via CRM-conversations (*<https://grafana.platform.prd.msgsndr.net/alerting/grafana/demqv0uteacjkf/view?orgId=1|source>*) AlertValues: Doc for this alert: <http://platform.docs/alerts/pubsub-unacked-age/> Hey, looks like the age of the Oldest Unacked message in the below subscription has gone above the configured threshold. :chart_with_upwards_trend: Subscription: crm-conversations-participants-sync-events-sub Age of the Oldest Unacked Messages(seconds): 2131 GCP Link: <https://console.cloud.google.com/cloudpubsub/subscription/detail/crm-conversations-participants-sync-events-sub?project=highlevel-backend>
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-09T08:11:28.464Z*