# Alert Investigation: CloudTasksQueueDepth

**Investigation ID**: inv-2026-12-06-04db433b
**Workload**: crm-conversations-storage-lifecycle
**Container**: crm-conversations-storage-lifecycle
**Cluster**: N/A
**Channel**: slack
**Detected**: 2026-12-06T22:18:36.669Z
**Status**: delivering

## Root Cause

**Summary**: Root cause remains undetermined. Scheduled deferred creation plausibly replenishes future-task inventory, and reporting limitations plausibly explain depth discontinuities. No two independent sources establish the complete chain from trigger to overdue backlog or consumer impairment. Do not infer successful draining, recovery, or a capacity shortage from queue depth alone.
**Confidence**: low
**Category**: undetermined

## Triage

**Primary Anomaly**: none
**Details**: Reported queue depth is 911,304 tasks, 9.11 times the threshold. No CPU, memory, traffic, or error anomaly is verified. Historical abnormality remains unknown; isAnomalous reflects threshold exceedance only. The similarly named worker has zero replicas, but its relationship to this Cloud Tasks queue is unverified.
**Anomalous**: Yes
**Deep Dive Direction**: YES — The triage direction remains correct: investigate overdue backlog and inventory replenishment. The zero-replica worker is a producer; conversations-api is the consumer.

More data is needed:
- Complete outstanding-task inventory: overdue count and oldest overdue age.
- Evidence explaining the 6.89-million task depth drop in one minute.
- Queue-scoped pending records and producer logs for December 5, 09:00–10:30 IST, linking original deletion/backfill events to task additions.
- Deployed producer revisions and scheduler timing to verify the deferred-creation path.

## Cross-Validation

**Confidence**: low

| Source | Finding | Agrees |
|--------|---------|--------|
| Cloud Tasks metrics and official documentation | Repeated depth drops toward one million are consistent with a documented reporting limitation. The 6,892,137-task drop cannot be explained by 180 successful dispatch attempts; deletion, purge, and reporting artifacts remain unresolved. | ✓ |
| Live Cloud Scheduler configuration and inspected source | Independently support a scheduled deferred-creation mechanism. December 5 execution, active deployed code, and queue-specific creation provenance were not verified, so they do not establish the incident trigger. | ✓ |
| Cloud Tasks inventory enumeration | No overdue records were observed among 1,110,000 examined records, but pagination remained incomplete. This later, non-snapshot scan cannot establish queue-wide or alert-time overdue inventory. | ✗ |
| Kubernetes and Slack deployment evidence | Corroborate the December 4 rollout of the similarly named producer. Zero replicas in the retained cluster do not demonstrate consumer failure, especially given reported private-cluster migration. | ✗ |
| Grafana, application logs, and Slack alert context | Slack confirms the reported threshold breach but contains no human diagnosis. Grafana was inaccessible, and log queries used the queue name as an unverified container identity; no consumer-health or causal correlation was established. | ✗ |

### Discrepancies
- The deep dive's medium confidence applies to the deferred-creation mechanism, not to an established root cause.
- December 5 metric discontinuities, the December 7 alert posting, and the later inventory scan are different windows; their causal relationship is unverified.
- Above-cap metric readings and enumeration exceeding the estimated queue count prevent treating reported depth as an exact inventory.
- Absent DeleteTask/PurgeQueue metric series do not exclude removals; audit verification timed out.
- Falsification remains incomplete: verify queue-specific due times, active producer revisions, creation provenance, and conversations-api dispatch outcomes. Predominantly future-scheduled inventory would undermine a consumer-backlog explanation.

## Deep Dive Findings

{
  "status": "partial",
  "confidence": "medium",
  "summary": "Scheduled deferred creation is supported by live scheduler configuration and source code. Queue-depth reporting has a documented limitation; the 6.89-million drop is not evidence of successful draining. Exact overdue inventory and deletion/backfill attribution remain unresolved.",
  "depth_discontinuity": {
    "verified_window_ist": "2026-12-05T09:38:00+05:30/2026-12-05T09:39:00+05:30",
    "depth_before": 7949180,
    "depth_after": 1057043,
    "successful_creations_during_minute": 182244,
    "successful_dispatch_attempts_during_minute": 180,
    "additional_discontinuities": [
      {
        "time_ist": "2026-12-05T09:17:00+05:30",
        "depth_before": 4291743,
        "depth_after": 1121198
      },
      {
        "time_ist": "2026-12-05T10:05:00+05:30",
        "depth_before": 3872727,
        "depth_after": 1000496
      }
    ],
    "documented_limitation": "Google documents a 1,000,000-task cap on reported queue depth. QueueStats.tasksCount is also an estimate.",
    "assessment": "Repeated returns toward one million support a reporting-limitation hypothesis. Documentation does not explain the exact above-cap readings or prove that removals did not occur.",
    "removal_checks": "The queue-scoped API metrics returned only CreateTask series for 09:00–10:30 IST. No DeleteTask or PurgeQueue series appeared; audit verification timed out, so removal remains unexcluded.",
    "sources": [
      "[Cloud Tasks limitations](https://docs.cloud.google.com/tasks/docs/common-pitfalls#maximum_reported_queue_depth_metric)",
      "[QueueStats reference](https://docs.cloud.google.com/tasks/docs/reference/rpc/google.cloud.tasks.v2beta3#queuestats)",
      "https://console.cloud.google.com/cloudtasks/queue/us-central1/crm-conversations-storage-lifecycle/metrics?project=highlevel-backend"
    ]
  },
  "outstanding_inventory": {
    "complete": false,
    "pages_read": 1110,
    "task_records_examined": 1110000,
    "scan_start_ist": "2026-12-07T04:10:15+05:30",
    "last_completed_page_ist": "2026-12-07T04:18:52+05:30",
    "observed_records_scheduled_before_scan_start": 0,
    "queue_wide_overdue_count": null,
    "queue_wide_oldest_overdue_age_seconds": null,
    "limitation": "Stopped the live traversal after approximately 8.6 minutes with pagination still outstanding. This is an incomplete, non-snapshot enumeration; zero observed overdue records cannot establish zero queue-wide overdue tasks or reconstruct alert-time inventory.",
    "queue_observation_before_scan": {
      "state": "RUNNING",
      "estimated_tasks_count": 799905,
      "executed_last_minute_count": 23995,
      "max_dispatches_per_second": 500
    }
  },
  "deferred_producer": {
    "live_scheduler_verified": {
      "jobs": [
        "automation-workflows-cloud-task-worker",
        "automation-workflows-cloud-task-worker-2"
      ],
      "schedule_ist": [
        "09:00 daily",
        "15:00 daily"
      ],
      "state": "ENABLED",
      "topic": "automation-workflows-cloud-task-events",
      "event_type": "start-cloud-task-worker",
      "latest_morning_attempt_ist": "2026-12-06T09:00:22+05:30",
      "limitation": "Current configuration and latest attempt verified; December 5 execution was not verified."
    },
    "source_verified": "The scheduler event initiates processing of overdue creation records and the entire current UTC day's eligible records. Deferred creation is scheduled six days before execution. Storage purge defaults to deletedAt plus 60 days.",
    "inference": "Under this deployed behavior, December 5 creation eligibility could derive from deletion timestamps around October 12, rather than new December 5 deletions.",
    "retained_deployments": [
      {
        "workload": "automation-workflows-cloud-task-create-worker",
        "revision": 58,
        "rollout_progressed_ist": "2026-12-04T14:35:07+05:30",
        "replicas": 0
      },
      {
        "workload": "automation-workflows-cloud-task-worker",
        "revision": 69,
        "rollout_progressed_ist": "2026-12-04T14:29:24+05:30",
        "replicas": 0
      }
    ],
    "deployment_limitation": "These are retained deployments in workers-us-central-production-cluster. Private-cluster queries timed out; active producer revisions and their correspondence to inspected source remain unverified."
  },
  "attribution_gap": {
    "pending_records": "No production MongoDB connector or mongosh executable was available. Queue-scoped pending-record counts were not obtained.",
    "required_collection": "workflows-pending-tasks",
    "required_filter": {
      "createParams.queueName": "crm-conversations-storage-lifecycle"
    },
    "required_fields": [
      "createdAt and createParams.body.deletedAt",
      "executeTaskCreationAt and taskStartTime",
      "isTaskCreated and taskCreatedAt",
      "taskName and gcpTaskName"
    ],
    "producer_logs": "ClickStack connector unavailable. Needed: December 5, 09:00–10:30 IST creation logs joined to pending records by task identifier, plus original storage-purge scheduling logs."
  },
  "log_queries_used": [
    {
      "query": "resource.type=\"cloud_tasks_queue\" AND resource.labels.queue_id=\"crm-conversations-storage-lifecycle\" AND protoPayload.serviceName=\"cloudtasks.googleapis.com\" AND timestamp>=\"2026-12-05T03:30:00Z\" AND timestamp<=\"2026-12-05T05:00:00Z\"",
      "limit": 5,
      "result": "Timed out after 40 seconds; no audit evidence obtained.",
      "log_explorer_url": "https://console.cloud.google.com/logs/query;query=resource.type%3D%22cloud_tasks_queue%22%20AND%20resource.labels.queue_id%3D%22crm-conversations-storage-lifecycle%22%20AND%20protoPayload.serviceName%3D%22cloudtasks.googleapis.com%22;timeRange=2026-12-05T03%3A30%3A00Z%2F2026-12-05T05%3A00%3A00Z?project=highlevel-backend",
      "url_results_verified": false
    }
  ],
  "next_action": "Obtain queue-filtered pending records and ClickStack producer logs to establish provenance, and finish inventory enumeration with explicit scan-time limitations. Do not infer recovery or change consumer capacity from depth alone.",
  "access_path": "Existing gcloud credentials, read-only Kubernetes access, Cloud Tasks and Monitoring APIs, local source, SQLite, and official Google documentation.",
  "production_changes": false,
  "messages_posted": false
}

## Evidence

### Related incidents
- [Same queue alert acknowledged by Valluru Reddy — 7 Dec](https://gohighlevel.slack.com/archives/C037P99NQGP/p1796592100000569)
- [Scheduled-messages queue alert replayed after authentication repair — 7 Dec](https://gohighlevel.slack.com/archives/C097UPY34QJ/p1796592112199089)
- [Workers build 1608 succeeded, including storage lifecycle — 4 Dec](https://gohighlevel.slack.com/archives/G01FL9T6UGL/p1796400046719379)
- [Workers build 1612 failed; affected stage unspecified — 5 Dec](https://gohighlevel.slack.com/archives/G01FL9T6UGL/p1796447405549829)
- [Conversations private-cluster migration reported complete — 5 Dec](https://gohighlevel.slack.com/archives/CMNNHMQUU/p1796449956185259)
- [Conversations builds started after Mailgun rotation — 6 Dec](https://gohighlevel.slack.com/archives/CMNNHMQUU/p1796581432542279)

## Investigation Timeline

**Deep dive passes**: 3
**Worker calls**: 13

**Total worker time**: 1934.4s

| Step | Type | Duration | Status |
|------|------|----------|--------|
| session_validation | decision | 36.8s | ✗ grafana: unknown |
| grafana-worker | worker | 122.2s | ✓ |
| kubectl-worker | worker | 144.3s | ✓ |
| log-explorer-worker | worker | 136.9s | ✓ |
| slack-worker | worker | 88.8s | ✓ |
| triage | worker | 17.0s | ✓ |
| triage_llm_ranking | decision | 12.8s | ✓ |
| deep_dive_pass_1 | worker | 286.1s | ✓ |
| follow_up_check | decision | 14.3s | ✓ |
| deep_dive_pass_2 | worker | 216.3s | ✓ |
| follow_up_check | decision | 11.9s | ✓ |
| deep_dive_pass_3 | worker | 822.9s | ✓ |
| cross_validation | worker | 24.2s | ✓ |

## Alert Context

```
||*<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/ITQ23G255AE2R|#142275 CloudTasks Queue Depth(Fallback Alert) > 100000&gt;* via CRM-conversations AlertValues: Hey, looks like the tasks in the below queue have gone above Cloudtask Queue: crm-conversations-storage-lifecycle Tasks in the Queue: 911304 :warning: GCP Link to the queue: <https://console.cloud.google.com/cloudtasks/queue/us-central1/crm-conversations-storage-lifecycle/metrics?project=highlevel-backend> If you want to update the threshold of this queue, please inform infra team. *<https://grafana.platform.prd.msgsndr.net/a/grafana-oncall-app/alert-groups/ITQ23G255AE2R|#142275 CloudTasks Queue Depth(Fallback Alert) > 100000&gt;* via CRM-conversations AlertValues: Hey, looks like the tasks in the below queue have gone above Cloudtask Queue: crm-conversations-storage-lifecycle Tasks in the Queue: 911304 :warning: GCP Link to the queue: <https://console.cloud.google.com/cloudtasks/queue/us-central1/crm-conversations-storage-lifecycle/metrics?project=highlevel-backend> If you want to update the threshold of this queue, please inform infra team.
```

---
*Generated by Alert Investigation Orchestrator [Codex] at 2026-12-06T22:49:56.201Z*