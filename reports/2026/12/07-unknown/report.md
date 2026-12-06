# Alert Investigation: CloudTasksQueueDepth

**Investigation ID**: inv-2026-12-06-a851846d
**Workload**: conversations-messages-schedule-events
**Container**: conversations-messages-schedule-events
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-06T21:21:52.199Z
**Status**: delivering

## Root Cause

**Summary**: Root cause remains undetermined. Evidence supports a depth-threshold breach within an already elevated weekly range, with successful dispatches continuing. Scheduled inventory is plausible but unproven; incident-time schedule horizons, overdue/retry counts and downstream outcomes are needed to distinguish expected inventory from impaired processing.
**Confidence**: low
**Category**: undetermined

## Triage

**Primary Anomaly**: none
**Details**: Reported queue depth was 442,409, 10.6% above threshold, at 02:49 IST on 5 December. No CPU, memory, traffic or error anomaly is established. Baseline and delivery health remain unknown because metrics connectivity and log permissions blocked verification. isAnomalous=false means unproven, not confirmed healthy.
**Anomalous**: No
**Deep Dive Direction**: YES — The triage direction remains correct: investigate scheduled inventory and producer activity. The threshold breach is verified, but sustained dispatch failure and root cause remain unproven.

Need incident-time overdue/retry counts; inventory by schedule horizon, extension tasks and year-9999 schedules; ClickStack producer records; deployed routing and final delivery outcomes; and alert evaluation history to reconcile 442,409 with Monitoring’s 432,263.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Cloud Monitoring | Seven returned daily minima exceeded 400,000 tasks; 442,409 falls within the observed 407,298–506,094 range. Successful attempts continued every returned minute around firing, arguing against a sustained queue-wide dispatch stoppage. | ✓ |
| Alert payload and local rule | The reported 442,409 exceeds the configured 400,000 threshold. This supports a threshold breach, not abnormal accumulation or delivery failure; the deployed rule remains unverified. | ✓ |
| Slack | Confirms replay of the December 5 alert on December 7, with no human-confirmed cause or recovery. Deployment and credential-rotation discussions do not establish queue impact. | ✓ |
| Application logs and Kubernetes | Cannot corroborate a causal mechanism: log access was denied, serving-workload mapping remains unknown, and the queue name is not a verified container identity. | ✗ |

### Discrepancies
- Alert depth 442,409 differs from the previously measured 432,263 by 10,146; evaluation timing and deployed configuration are unresolved.
- Triage's unavailable baseline was superseded by Monitoring evidence of persistently elevated depth; baseline sample completeness remains unverified.
- Empty log histograms and false detection flags do not establish healthy processing, particularly with an unverified container filter.
- Successful attempts falsify sustained total dispatch stoppage, but do not exclude partial failures, overdue tasks, retries or downstream delivery failures.
- Scheduled-inventory accumulation lacks independent corroboration from task schedules and producer lifecycle records; no proposed root cause meets the two-source causal-validation requirement.

## Deep Dive Findings

{
  "status": "partial",
  "root_cause": null,
  "causal_confidence": "low",
  "summary": "New Monitoring evidence argues against a sustained queue-wide dispatch outage. Depth exceeded 400,000 throughout the returned seven-day baseline; scheduled-inventory accumulation remains plausible but unproven.",
  "new_findings": {
    "dispatch_health": {
      "source": "Cloud Monitoring API using local gcloud authentication",
      "window_ist": "2026-12-05 01:49–03:19",
      "returned_minute_intervals": 90,
      "successful_attempts": 18958,
      "successful_attempts_per_minute": {
        "minimum": 143,
        "maximum": 840
      },
      "unavailable_attempts": 0,
      "other_response_code_series_returned": false,
      "interpretation": "Successful dispatches continued in every returned minute. This contradicts a sustained queue-wide dispatch stoppage, but does not establish unique-task retry counts or final message delivery."
    },
    "seven_day_baseline": {
      "window_ist": "2026-11-28 02:49:10 through 2026-12-05 02:49:10",
      "aggregation": "Seven 24-hour buckets, queried separately with ALIGN_MIN and ALIGN_MAX",
      "minimum_depth": 407298,
      "maximum_depth": 506094,
      "latest_bucket_range": [417935, 444439],
      "interpretation": "All returned daily minima exceeded 400,000. The reported 442,409 is within the preceding week's observed range; a new inventory surge at firing time is not established.",
      "limitation": "Aggregates do not independently establish completeness of underlying minute samples."
    },
    "alert_rule": {
      "source": "Local platform-backend/terraform/grafana/production/platform/alerts.tf:4744 and alerts.tfvars:7990",
      "datasource": "Cloud Monitoring / stackdriver; model UID LI7N5rfVz",
      "query": "One-minute mean depth, grouped by queue_id",
      "lookback": "10 minutes",
      "reducer": "last",
      "condition": "B > 400000 for 5 minutes",
      "error_and_no_data_behavior": "OK",
      "payload_corroboration": "Saved alert payload contains B=442409 and metric.name=value_depth_mean_mean, consistent with the local rule.",
      "interpretation": "The local rule does not use a ten-minute average. The 10,146-task discrepancy with the previously measured 432,263 remains unresolved.",
      "limitation": "Incident-time deployed rule and evaluation history are unverified; the Grafana host connection timed out again."
    }
  },
  "unresolved": {
    "incident_time_overdue_count": null,
    "incident_time_retry_count": null,
    "inventory_by_schedule_horizon": null,
    "extension_task_count": null,
    "year_9999_schedule_count": null,
    "december_producer_attribution": null,
    "deployed_routing": null,
    "final_message_delivery": null
  },
  "access_limits": [
    "No ClickStack connector is available in this executor; production-log guidance directs queries there after the GCP Logging cutover.",
    "Grafana HTTPS connectivity timed out, blocking live rule and evaluation-history verification.",
    "Delegation failed to load child-thread context; targeted checks continued directly."
  ],
  "queries_used": {
    "monitoring_attempts": {
      "filter": "metric.type=\"cloudtasks.googleapis.com/queue/task_attempt_count\" AND resource.labels.queue_id=\"conversations-messages-schedule-events\"",
      "window_utc": "2026-12-04T20:19:10Z/2026-12-04T21:49:10Z",
      "aggregation": "None"
    },
    "monitoring_baseline": {
      "filter": "metric.type=\"cloudtasks.googleapis.com/queue/depth\" AND resource.labels.queue_id=\"conversations-messages-schedule-events\"",
      "window_utc": "2026-11-27T21:19:10Z/2026-12-04T21:19:10Z",
      "alignment_seconds": 86400,
      "aligners": ["ALIGN_MIN", "ALIGN_MAX"]
    },
    "log_queries": [],
    "log_explorer_urls": []
  },
  "next_evidence_needed": [
    "Incident-time task inventory or lifecycle records containing scheduleTime, original extension schedule, attempts and completion.",
    "ClickStack creation records grouped by producer and schedule horizon, joined to downstream delivery outcomes.",
    "Deployed alert definition and evaluation history for alert group IQ2U4URZ7XZ1P."
  ],
  "source_urls": {
    "queue_metrics": "https://console.cloud.google.com/cloudtasks/queue/us-central1/conversations-messages-schedule-events/metrics?project=highlevel-backend",
    "alert_group": "https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IQ2U4URZ7XZ1P",
    "production_logs": "https://hyperdx.clickhouse.cloud"
  }
}

## Evidence

### Logs
- [Log Explorer query](https://console.cloud.google.com/logs/query;query=resource.type%3D%22k8s_container%22%0Aresource.labels.container_name%3D%22conversations-messages-schedule-events%22%0Aseverity%3E%3DERROR;timeRange=2026-12-04T21%3A14%3A10Z%2F2026-12-04T21%3A24%3A10Z?project=highlevel-backend)

### Related incidents
- [Mailgun rotation: Conversations redeployments reported complete — 4 Dec](https://gohighlevel.slack.com/archives/C03FV5D6PAQ/p1796347594018519)
- [Database rotation and additional Conversations restart request — 4–5 Dec](https://gohighlevel.slack.com/archives/CMNNHMQUU/p1796328011243679)
- [Nearby throttled indexing backlog; replica cap intentionally retained — 4–5 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796405182229009)
- [Private-cluster migration deployments and production sanity reported complete — 5 Dec](https://gohighlevel.slack.com/archives/CMNNHMQUU/p1796449956185259)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 1113.9s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 37.1s | ✗ grafana: unknown |
| grafana-worker | worker | 110.3s | ✓ |
| kubectl-worker | worker | 79.0s | ✓ |
| log-explorer-worker | worker | 181.2s | ✓ |
| slack-worker | worker | 99.5s | ✓ |
| triage | worker | 14.4s | ✓ |
| triage_llm_ranking | decision | 11.9s | ✓ |
| deep_dive_pass_1 | worker | 227.7s | ✓ |
| follow_up_check | decision | 11.9s | ✓ |
| deep_dive_pass_2 | worker | 178.0s | ✓ |
| follow_up_check | decision | 11.9s | ✓ |
| deep_dive_pass_3 | worker | 130.6s | ✓ |
| cross_validation | worker | 20.4s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IQ2U4URZ7XZ1P|#142262 CloudTasks Queue Depth > 400000&gt;* via CRM-conversations __orgId__: 1 __values__: {"B":442409,"C":1} AlertValues: Hey, looks like the tasks in the below queue have gone above Cloudtask Queue: conversations-messages-schedule-events Tasks in the Queue: 442409 :warning: GCP Link to the queue: <https://console.cloud.google.com/cloudtasks/queue/us-central1/conversations-messages-schedule-events/metrics?project=highlevel-backend> If you want to update the threshold of this queue, please inform infra team. __panelId__: 37 __dashboardUid__: ljk42gnVk __value_string__: [ var='B' labels={metric.name=value_depth_mean_mean, resource=conversations-messages-schedule-events} value=442409 ], [ var='C' labels={metric.name=value_depth_mean_mean, resource=conversations-messages-schedule-events} value=1 ] delivery_recovery: Replayed after correcting the Grafana authentication credential original_starts_at: 2026-12-04T21:19:10.000Z *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/IQ2U4URZ7XZ1P|#142262 CloudTasks Queue Depth > 400000&gt;* via CRM-conversations __orgId__: 1 __values__: {"B":442409,"C":1} AlertValues: Hey, looks like the tasks in the below queue have gone above Cloudtask Queue: conversations-messages-schedule-events Tasks in the Queue: 442409 :warning: GCP Link to the queue: <https://console.cloud.google.com/cloudtasks/queue/us-central1/conversations-messages-schedule-events/metrics?project=highlevel-backend> If you want to update the threshold of this queue, please inform infra team. __panelId__: 37 __dashboardUid__: ljk42gnVk __value_string__: [ var='B' labels={metric.name=value_depth_mean_mean, resource=conversations-messages-schedule-events} value=442409 ], [ var='C' labels={metric.name=value_depth_mean_mean, resource=conversations-messages-schedule-events} value=1 ] delivery_recovery: Replayed after correcting the Grafana authentication credential original_starts_at: 2026-12-04T21:19:10.000Z
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-06T21:40:47.698Z*